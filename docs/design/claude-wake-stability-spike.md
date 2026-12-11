# Spike: stable, consistent cross-host Claude wake delivery (workflowd-8j3)

Status: spike conclusion, 2026-12-11. Exit deliverable for bead workflowd-8j3,
informed by the production evidence in epic workflowd-udrq (a coordinator
dispatching dozens of codex:local runs over a week, October 2026).

## Conclusion in three lines

1. **No-go on the ACP adapter; go on the Claude Agent SDK** as the resume
   effector, swapped in behind `ClaudeResumeExecutorPort` with the wire
   contract unchanged.
2. **Resume is the agent-to-agent durable-work primitive only.** A resume can
   never reach a live session; live coordinator sessions get completion
   through the workflowd channel, which needs three hardening fixes (durable
   watches, whole-mailbox delivery, full `final_message`) before it is leaned
   on.
3. The delivery pipeline itself (custody, atomic handoff, NATS at-least-once,
   runner fencing) is in materially better shape than when this spike was
   filed; the remaining stability work is sized below as five small/medium
   beads, not a rebuild.

## What changed since the spike was filed (2026-08-31)

The spike predates most of the current last-hop machinery. As of `main` at
PR #166:

- The remote command plane and per-host runner exist and carry `claude_resume`
  jobs (`src/remote/claude-resume-producer.ts`, `src/remote/transport.ts`,
  `docs/remote-runner.md`).
- PR #105 made wait consumption and resume-request creation atomic: the
  handoff reducer registers the resume request and enqueues the job in one
  SQL transaction (`src/kernel/agent-handoff-reducer.ts:124-159`), and a
  parent whose custody is gone gets an `agent_wake_failed` notice written to
  both the parent wake mailbox and the caller mailbox
  (`src/kernel/agent-wake-failure.ts`). This addresses the silent drop in
  workflowd-udrq.8.
- Resume requests are routed by the parent session's `owning_host_id` read
  from kernel custody (`agent-handoff-reducer.ts:65-72,130`), and the worker
  refuses a checkpoint whose `hostId` is not its own
  (`src/kernel/claude-resume-worker.ts:277-285`).
- A failure-detail channel exists end to end on the wire
  (`RemoteJobResultDocument.failureDetail`,
  `claude-resume-worker.ts:293,467-469`) — but see Operability: the executor
  does not fill it.
- The workflowd channel exists (`src/mcp/channel.ts`): a stdio MCP proxy that
  watches the caller mailbox after `dispatch_agent` and pushes one
  `notifications/claude/channel` event with the complete mailbox row.

## Production evidence (epic workflowd-udrq)

What held up: first-token-verified receipts, and the durable caller mailbox —
after a host reboot every result was recoverable with `read_agent_mailbox`.
The terminal row is written in the same transaction as the state change
(`src/kernel/agent-run-store.ts:435-476`) and is the system's source of truth.

What did not hold up:

- **Hearing back required polling** (one `wait-mailbox.sh` per job plus a
  loop), and the pollers died with the coordinator's host (udrq.1).
- **A wake ran on the wrong host** and another was consumed without a resume
  request before PR #105 (udrq.8, partially fixed, in progress).
- **`cli_failed` carried no cause** (udrq.9, still open — see Operability).
- **The channel delivers only the first mailbox message**, so
  `agent_wake_failed` notices queued behind the terminal row are never pushed
  (udrq.12, confirmed at `src/mcp/channel.ts:141-145`: the watch settles on
  `messages[0]`).
- The channel's watch list is process memory only (`channel.ts` `watched`
  map), so a restart or reboot silently stops delivery for every in-flight
  run.

## Spike question 1 — delivery effector: ACP vs Agent SDK vs CLI

The current effector shells two `claude -p --resume` turns (wake, then
schema-bearing extraction with one feedback retry) via `ClaudeCliPort.resume`
(`src/remote/claude-resume-executor.ts:120-204`). Known weaknesses: a headless
continuation does not reliably execute a multi-step wake instruction, output
is scraped from a JSON envelope on stdout, and the process boundary gives no
mid-turn signal.

Assessment of the three candidates, December 2026:

| Candidate | State | Verdict |
| --- | --- | --- |
| ACP adapter (`@agentclientprotocol/claude-agent-acp`) | 0.117.0; multiple preview releases per day (sixteen on 2026-12-10 alone); the session-resume surface the spike cared about was `unstable_`-prefixed when researched | **No-go now.** The churn rate means any pin is stale in days, and the adapter adds a protocol layer that buys nothing here: `session/load` replays into a new headless process, exactly like CLI resume. Revisit only if an editor-grade ACP surface becomes a requirement. |
| Claude Agent SDK (`@anthropic-ai/claude-agent-sdk`) | 0.3.x, actively maintained, first-party | **Go.** `resume` with a native session id continues the `~/.claude/projects` lineage; the SDK gives programmatic multi-turn control, structured output, and permission modes — the three things the two-shelled-turn effector lacks. |
| Keep CLI + resident wrapper | Works today | Fallback. Keep as the composition default until the SDK executor passes the smoke gate below. |

**Decision gate before the swap lands** (one afternoon, on a host with real
sessions): resume a CLI-created session id through the SDK and confirm (a) the
continuation appears in the same `~/.claude/projects` lineage, (b) a
three-step wake instruction is executed to completion, (c) a structured
answer matching an output contract comes back without the stdout-envelope
scrape. The swap point is exactly `ClaudeResumeExecutorPort.execute`; the
daemon lifecycle, NATS transport, custody and fencing are untouched, and the
wire contract (`ClaudeResumeJobV1`, failure-reason enum) stays as is.

Important reframe from production: **neither ACP nor the SDK changes what a
resume is.** Every variant spawns a headless continuation. The effector choice
is about executing the wake reliably, not about reaching a live terminal —
that is question 5.

## Spike question 2 — reliability envelope

Define the envelope as a regression + soak matrix over the existing remote
simulation (`docs/remote-simulation.md`), extended with a claude arm:

| Axis | Cases |
| --- | --- |
| Turn timing | wake during a long/reasoning child turn; extraction slower than `turnTimeoutMs`; lease renewal racing turn end |
| Credentials | expired OAuth on the owning host; revoked mid-run; per-host login drift (the recurring mint failure) |
| Host availability | owning host down at completion; down mid-delivery (after `-wake`, before `-extract`); reboot between the two turns (exercises `recover` / `hasDelivery`, `claude-resume-executor.ts:206-220`) |
| Redelivery | duplicate NATS delivery of the same job; daemon restart with a parked `sending` request; runner result published but reply lost |
| Capacity | provider 429/503 during the wake turn (should surface as a typed provider failure, not `cli_failed`) |

Success criterion per cell: exactly one visible wake or one typed
`operator_required` with a cause, never silence. Measured success rate over
the soak is the number to publish; the spike's judgment is that the pipeline
upstream of the effector already supports this bar, and the matrix exists to
prove the effector.

## Spike question 3 — consistency

Most of the exactly-one-visible-wake chain is now structural: terminal write
and mailbox insert share a transaction with `ON CONFLICT DO NOTHING`
(`agent-run-store.ts:473`); wait consumption, resume-request registration and
job enqueue share a transaction (PR #105); the runner inbox/outbox fences
duplicate execution; `recover` refuses to re-send a wake whose first turn
never recorded a delivery. The remaining consistency risk is at the effector
(a wake turn that executed but whose envelope was lost produces a retry that
re-prompts the session). The SDK executor should adopt the same
delivery-id-keyed idempotency the CLI port exposes (`hasDelivery`). Verify
with the claude soak arm; no design change needed.

## Spike question 4 — operability

- **Causes are dropped at the executor, not the plumbing.**
  `failureOutcome` maps any unrecognized error to bare `cli_failed` /
  `cli_timeout`, discarding `error.cause.message`
  (`src/remote/claude-resume-executor.ts:69-76`), while the worker already
  records `failureDetail` as observation detail when present
  (`claude-resume-worker.ts:293,467-469`). Filling `failureDetail` (after the
  existing credential redaction) closes udrq.9 with a small change.
- Mind the redaction regex (`src/sandbox/diagnostics.ts:53`): it erases the
  remainder of a line after words like `token`, which can delete the very
  evidence (`token_revoked: …`) a cause is meant to carry. Preserve the
  classification before redacting the value.
- Wake outcomes should be readable where operators already look:
  `job_status` should carry the observation reason + detail for a
  `resume-parent` job, and an `agent_wake_failed` notice must reach the
  channel (udrq.12 fix) rather than only the mailbox.

## Spike question 5 — live / interactive sessions

Out of scope for resume, permanently: a resume is a separate headless process
by construction. The production order (udrq.1) is the right one — client
built-in inbox first, then a streaming read, never polling. Concretely:

- The **workflowd channel is the live-session delivery path.** It already
  pushes the complete mailbox row (no 8 KiB truncation) into the Claude Code
  session that dispatched. It needs: (a) durable watches — persist the watch
  set daemon-side (derivable from open caller mailboxes) and re-arm on channel
  start, so a reboot resumes delivery; (b) whole-mailbox delivery — emit every
  mailbox message, not `messages[0]` once (udrq.12); (c) an exit from the
  `--dangerously-load-development-channels` flag, or a documented fallback
  when the client drops the notification.
- The **resume path stays for unattended parents** (an agent session parked
  between turns), where branching a continuation is the point.
- Codex-thread delivery already exists for daemon-owned resident threads
  (`src/resident/delivery.ts`); extending it to external Codex coordinators is
  udrq.1 scope, not this spike's.
- Wake prompts that exceed `MAX_CLAUDE_RESUME_PROMPT_BYTES` (8192,
  `src/remote/contract.ts:9`) null `final_message` and substitute a ref
  (`agent-handoff-reducer.ts:108-120`). That is acceptable for resumes — the
  woken agent can call `read_agent_mailbox` — but the wake prompt should say
  so explicitly, naming the tool and mailbox id, so the parent retrieves the
  full message instead of treating null as absent.

## Sized implementation plan

| # | Work | Size | Covers |
| --- | --- | --- | --- |
| 1 | Executor fills `failureDetail` from the underlying cause (post-redaction), classification preserved before value redaction | S | udrq.9 |
| 2 | Channel hardening: daemon-persisted watches re-armed on start; deliver every mailbox message; receipt text documents the re-arm | M | udrq.1 (Claude), udrq.12 |
| 3 | SDK effector behind `ClaudeResumeExecutorPort`, gated on the lineage/multi-step/structured-output smoke test; CLI port kept as composition fallback | M | workflowd-13k (reframed) |
| 4 | Claude arm in the remote-simulation soak over the question-2 matrix; publish the measured success rate | M | spike Q2/Q3 |
| 5 | Oversized-wake prompt names `read_agent_mailbox` + mailbox id as the retrieval step | S | udrq.1 (completeness) |

Order: 1 and 5 are independent and immediate; 2 unblocks production reliance
on live delivery; 3 then 4 (the soak should measure the effector we intend to
keep).

## Go/no-go

**ACP adapter: no-go** as the effector. **Claude Agent SDK: go**, behind the
existing port, gated on the smoke test above. **Live-session delivery: go on
the channel**, conditional on plan items 2; resume is explicitly not the
mechanism for live sessions.

## Appendix: epic workflowd-udrq findings recorded on the beads

Written to the Beads during this spike (2026-12-11) and mirrored here because
`bd dolt push` was refused from the spike's environment (HTTP 403 on the
authenticated upload lane); re-sync from a credentialed machine re-publishes
the notes, and this appendix is the durable copy meanwhile.

**udrq.2 (typed failure reasons) — root causes on `main`:**

1. 401/`token_revoked` is unclassifiable: `ProviderFailure.reason` has only
   `model_at_capacity | provider_rate_limited` (`src/provider-failure.ts:3-6`).
2. The resident preflight discards the cause — any failure becomes
   `cli_unusable` / "resident Codex app-server unavailable"
   (`src/resident/service.ts:855-870`), mapped to `executor_unavailable`
   (`agent-run-ingress.ts:904-915`); the host-socket path drops exit code and
   stderr the same way (`src/agent-host/client.ts:350-367`). Neither
   `codex login status` nor `account/read(refreshToken: false)` can see a
   revoked token, so the catalog still reads `available`.
3. `resident_turn_failed` with no cause: `finish()` defaults the diagnostic
   (`src/resident/service.ts:344-375`); the 20-minute stall path at `:778`
   (the stuck-Storybook case) records only an `uncertain` inbox marker,
   never the word "stalled"; diagnostics are recorded only when the run is
   `verified` (`:359-368`).
4. Resident app-server stderr is never captured (`stderr: "ignore"`,
   `src/resident/process.ts:52`; transient units go to journald unread).
5. `final_message` has no table column (it lives in the `resident_inbox`
   JSON, first terminal write wins); on any turn error it is overwritten by
   a 512-byte redacted error preview (`src/kernel/agent-run-cli.ts:548`,
   `src/resident/service.ts:446-450`). Suggested shape: a typed reason union
   at the three mapping points, a short evidence excerpt plus
   `final_message_ref` always, and the error preview moved to `diagnostic`
   instead of replacing the agent's message.

**udrq.3 (resident CI subscription 403s) — residue after PR #101:** the
shutdown is half-finished. `README.md:408` still tells workers to register
with `subscribe_to_event` / `subscribe.ts`, and launch still injects
`WORKFLOWD_CODEX_RESIDENT_SOCKET` + `WORKFLOWD_RUN_ID` into every worker
environment (`src/resident/service.ts:213-217`, forwarded by
`src/agent-host/client.ts:331-332`), so the disabled surface stays reachable
and every refusal collapses to a bare `{"status":403}`
(`src/worker-identity/peer.ts:117-118`). New OpenCode runs can never pass:
`prepare()` attaches with a null `capability_hash`
(`src/resident/opencode.ts:54-68`) and `WORKFLOWD_SUBSCRIPTION_CAPABILITY` is
never set. Either stop injecting the socket variables and fix `README.md:408`,
or return a typed refusal naming the cause.

**udrq.4 (serialise shared writes) — design options:** nothing in the daemon
serialises shared remote writes, and no code knows workers run `bd dolt push`
(the instruction lives only in the rpi-\* skills and `AGENTS.md`, so ~10
concurrent stage-end pushes is the designed outcome). Host-local locks cannot
cover leased Actions runners or remote NATS hosts. Best-fit primitives:
`sandbox_lease_operations` + `withOperation`
(`src/sandbox/migration.ts:50-97`, `src/sandbox/store.ts:97-205`) — a durable,
expiring, generation-fenced per-key owner — keyed per `(repository, ref)`;
and the sealed-result push pattern (`src/kernel/sealed-result.ts:1346-1385`),
where workers hand the push to the daemon (as sandboxes already must: gateway
git is upload-pack only, `docs/capability-gateway.md:52-66`) rather than
locking around their own push. Recommendation: a daemon-owned per-remote push
queue (Beads first), exposed over MCP and the capability-gateway run routes,
with the mint flock kept only for out-of-band humans.
