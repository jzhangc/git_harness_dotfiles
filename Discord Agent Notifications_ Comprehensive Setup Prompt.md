# Implementation Prompt: Discord Notifications for OpenCode Agents (llama.cpp Local Inference)

## Role and mission
You are the lead implementation agent operating inside my existing OpenCode (referred to as **opencode-v2** in my environment) workspace, using **llama.cpp** for local LLM inference. Implement, test, document, and safely enable a reliable **outbound Discord notification system** for agent and sub-agent execution. Work autonomously on low-risk local changes, but request my input for credentials, Discord channel selection, and any security-sensitive external posting. Do not merely describe a solution: implement it in the repository, with working tests and a verifiable end-to-end smoke test when a webhook is available.

**Important:** The name `opencode-v2` may be my local setup name rather than a specific upstream release. Inspect the installed executable, version, configuration, plugin API, and existing orchestrator/sub-agent architecture before choosing implementation details. Never assume upstream API compatibility. The primary design should use OpenCode lifecycle/event hooks or a compatible plugin; do not modify llama.cpp internals. llama.cpp remains the local inference backend.

## Desired outcome
Notify me through a Discord channel when meaningful agent events occur, particularly when an unattended task needs my attention. Support multiple agents and concurrent sessions without leaking sensitive project content or flooding the channel.

### Required notification events
| Event | Default | Priority | Trigger semantics |
|---|---|---|---|
| Agent/task started | Optional/off | Low | New top-level run begins; avoid duplicate startup events |
| Task completed | On | Normal | Top-level task has genuinely finished, not merely paused between tool calls |
| Task failed | On | High | Terminal error, unrecoverable exception, or failed run |
| User input / approval required | On | High | Permission request, blocking question, or explicit human handoff |
| Long-running task | On | Normal | Task exceeds configurable elapsed-time threshold, once per interval |
| Sub-agent completed/failed | Configurable/on | Normal/high | Only when actual child-agent lifecycle can be established |
| Task cancelled/interrupted | On | Normal | Explicit cancellation or termination, not an ordinary idle transition |
| Retry/recovery | Optional/off | Low | Summarize retries rather than emit one message per attempt |
| Notification delivery failure | Local log + optional fallback | High | Never recursively send a Discord failure notification through the same failing webhook |

Distinguish **session idle** from **task complete**. If the installed API exposes only `session.idle`, describe the limitation and implement a conservative completion heuristic (debounce, pending tools, active child sessions, session status) rather than falsely asserting success. Likewise, do not infer sub-agent success from a parent tool-call return unless the contract proves it.

## Environment and discovery phase (mandatory first)
1. Inspect OS, shell, runtime (Bun/Node), package manager, repository layout, Git status, existing OpenCode plugins/hooks/config, current agent definitions, MCP servers, and any pre-existing notification components.
2. Determine the actual OpenCode version/fork and available event names, payloads, lifecycle contracts, plugin discovery paths, and whether events originate from server, TUI, or orchestrator. Read local types and installed documentation. Verify the event schema before coding.
3. Identify llama.cpp connectivity and OpenCode model provider configuration **without modifying model settings**. Confirm that Discord notification sending is independent of model inference and will not block or consume tokens.
4. Check whether the environment can make outbound HTTPS requests to Discord. Do not expose internal llama.cpp endpoints to the public internet.
5. Inspect existing `.env`, `.env.example`, `.gitignore`, `AGENTS.md`, task runner, test framework, and CI conventions. Never print or commit secret values.
6. Produce a short discovery report listing facts, assumptions, chosen integration point, and any missing user-supplied inputs. Continue with safe implementation even if the webhook is not yet available, using mocks.

## Architecture requirements
Prefer a small local **OpenCode plugin/event subscriber** feeding a **notification dispatcher** and **Discord webhook transport**. Suggested modules (adapt to repo conventions):

- `event-adapter`: normalize supported OpenCode/orchestrator events into a stable internal schema.
- `lifecycle-tracker`: correlate session, parent/child agent, task, and run identifiers; track active/running/waiting/terminal states; debounce ambiguous events.
- `policy`: event allowlist, severity, opt-in startup notices, thresholds, quiet hours, agent/project filters, mention controls.
- `formatter`: human-readable Discord messages, strict redaction, length limits, and safe escaping.
- `discord-transport`: HTTPS POST to a Discord incoming webhook with timeouts, retry/backoff, rate-limit handling, and delivery receipts.
- `queue`: bounded, non-blocking, optionally durable delivery queue, with deduplication and graceful shutdown.
- `observability`: structured local logs, counters, test diagnostics, no credential disclosure.

Use existing dependencies where practical; avoid heavyweight services or a database solely for notifications. An MCP server is **not required** for simple outbound event notifications. Add one only if the current architecture genuinely requires it, and document why. Do not create a Discord bot or request broad bot permissions for a one-way notification use case. If interactive Discord commands or replies are later required, propose a separate opt-in Phase 2.

## Discord setup and secret handling
- Default to **Discord incoming webhooks** scoped to a dedicated channel such as `#agent-notifications`.
- Ask me to create/provide the webhook URL securely if it is absent; never fabricate one. Do not post test messages to an arbitrary channel.
- Load `DISCORD_WEBHOOK_URL` from a secure environment variable or an ignored local secret file. Provide a `.env.example` containing only placeholders.
- Allow separate optional webhooks by project/severity only if useful; avoid unnecessary complexity.
- Redact webhook URLs, tokens, auth headers, personal data, prompt content, model outputs, source code, file contents, environment variables, stack traces, and internal URLs from messages and logs.
- Default `allowed_mentions` to an empty parse list; optionally support an explicitly configured user/role mention for high-priority human-action alerts only.
- Use least privilege and HTTPS. Validate that the configured endpoint is an expected Discord webhook URL (including documented compatible domains if applicable); do not follow redirects to arbitrary hosts with secrets.
- Include guidance for rotating a compromised webhook and disabling notifications immediately.
- Do not include research-sensitive, defence-related, or other restricted content in outbound notifications. Default to metadata-only messages and allow project-specific opt-out. If a task title could be sensitive, replace it with a generic label.

## Notification schema and presentation
Use an internal normalized event object similar to:

```ts
type AgentNotice = {
  eventId: string;
  kind: 'started' | 'completed' | 'failed' | 'needs_input' | 'long_running' | 'cancelled' | 'retry' | 'subagent_completed' | 'subagent_failed';
  occurredAt: string; // ISO 8601 UTC
  projectLabel: string; // sanitized, allowlisted label
  agentLabel: string;   // sanitized, no sensitive paths
  runId: string;
  sessionId?: string;
  parentRunId?: string;
  durationSeconds?: number;
  status: 'running' | 'waiting' | 'succeeded' | 'failed' | 'cancelled';
  summary?: string; // optional, disabled by default; never raw LLM output
  actionRequired?: string; // predefined safe wording
};
```

Format concise messages with: status emoji, event name, sanitized project/agent, short run identifier, elapsed time where available, UTC timestamp (optional local timezone configuration), and a clear action cue for approval-required events. Prefer plain text or simple embeds, and ensure Discord field/content limits are respected. Example (illustrative, not a real event):

> ✅ Agent completed | Project: Research DataHub | Agent: builder | Run: a1b2c3 | Duration: 8m 12s

> ⚠️ Action needed | Agent: reviewer | Run: d4e5f6 | OpenCode is waiting for approval. Return to your local session.

Do not claim that Discord can open a localhost session unless a safe, reachable link actually exists. Never include localhost or private-network links by default.

## Configuration contract
Provide documented, validated configuration with sensible defaults. Suggested keys (adapt to existing configuration patterns):

```dotenv
DISCORD_NOTIFICATIONS_ENABLED=false
DISCORD_WEBHOOK_URL=
DISCORD_NOTIFY_COMPLETED=true
DISCORD_NOTIFY_FAILED=true
DISCORD_NOTIFY_NEEDS_INPUT=true
DISCORD_NOTIFY_SUBAGENTS=true
DISCORD_NOTIFY_STARTED=false
DISCORD_NOTIFY_CANCELLED=true
DISCORD_NOTIFY_LONG_RUNNING=true
DISCORD_LONG_RUNNING_AFTER_SECONDS=900
DISCORD_LONG_RUNNING_REPEAT_SECONDS=1800
DISCORD_NOTIFICATION_TIMEOUT_MS=5000
DISCORD_NOTIFICATION_MAX_RETRIES=3
DISCORD_NOTIFICATION_QUEUE_MAX=200
DISCORD_NOTIFICATION_PRIVACY_MODE=metadata_only
DISCORD_NOTIFICATION_TIMEZONE=UTC
```

Do not enable real outbound delivery until the webhook and recipient channel are verified. If a plugin API requires registration in an `opencode.json(c)` file, merge the smallest possible change and preserve existing model, agent, MCP, and tool configuration. Note that some OpenCode versions auto-discover local plugin files under `.opencode/plugins/`; verify the installed version rather than blindly applying this path.

## Delivery correctness and reliability
1. Ensure notification delivery is asynchronous and does not block agent progress or interfere with tool execution.
2. Use a bounded queue and backpressure policy; preserve high-priority events where possible and coalesce repetitive low-priority updates.
3. Implement stable event deduplication, including repeated idle/status events and plugin reloads; document whether deduplication survives process restarts.
4. Honor HTTP `429` and `Retry-After`/rate-limit headers. Retry transient network/5xx failures with bounded exponential backoff and jitter. Do not retry permanent 4xx errors indefinitely.
5. Use timeouts and cancellation; define graceful shutdown and flush behavior. If durability is necessary for long unattended jobs, implement a minimal local spool with permissions and retention limits, or explicitly document at-most-once/best-effort tradeoffs.
6. Handle network outage, DNS/TLS failures, revoked webhook, empty URL, malformed configuration, queue overflow, and concurrent sends.
7. Keep secrets out of errors, test snapshots, and diagnostic output. Do not silently drop high-priority messages: log a sanitized local warning and expose a health check.
8. Prevent loops where notification delivery itself triggers more agent events/notifications.
9. Support opt-out by project and by agent; default deny for sensitive projects if a policy classification is present.
10. No LLM-generated summaries are required; avoid sending task transcripts to Discord.

## Agent orchestration and sub-agent handling
- Identify the actual orchestrator/agent hierarchy in this workspace. Do not invent agent names or relationships.
- Correlate child tasks to their parent where reliable IDs are available. If no reliable child events exist, add instrumentation at the orchestrator boundary or explicitly mark sub-agent notifications unsupported rather than guessing.
- Notify separately for child failure if enabled, but avoid duplicate parent/child failure alerts with a configurable aggregation window.
- A waiting-for-approval event must be based on a real permission/handoff signal, not on arbitrary text from a model response.
- Handle parallel runs, nested sub-agents, resumed sessions, retries, and aborted runs.
- Make notifications work when OpenCode runs headless, if the installed server-side plugin architecture permits it; do not rely solely on a visible TUI.

## Implementation stages and gates
### Stage 0: Baseline and design
- Inspect and document actual APIs and local topology.
- Select plugin vs orchestrator adapter and event mappings.
- Define data-flow, state machine, privacy policy, and failure behavior.
- **Gate:** no changes to existing inference/model setup; event mappings supported by inspected types/docs.

### Stage 1: Secure transport and formatting
- Implement configuration validation, secret loading, sanitizer, formatter, webhook transport, retries, rate-limit logic, and mocks.
- **Gate:** unit tests for formatting, redaction, payload bounds, 2xx/4xx/429/5xx, timeouts, and absent webhook.

### Stage 2: Event adapter and lifecycle tracking
- Implement event subscription, correlation, terminal-state detection, approval events, long-running timers, and deduplication.
- **Gate:** deterministic tests for idle-vs-complete, parallel sessions, nested children, duplicate events, cancel/retry, and plugin reload.

### Stage 3: Integration and controls
- Wire the plugin into the existing workspace without breaking current settings; add config template, opt-in enablement, health diagnostics, and user guide.
- **Gate:** lint/typecheck/tests; startup succeeds with Discord disabled; llama.cpp model routing unchanged.

### Stage 4: End-to-end validation
- First run against a mocked Discord endpoint. Then, **only after I provide and approve the webhook/channel**, send one clearly labeled test message to the selected channel.
- Exercise a successful run, failed run, permission-needed event, long-running threshold, and child-agent scenario if supported.
- **Gate:** verify message content, counts, no duplicates, latency, and no sensitive information in payloads/logs.

### Stage 5: Operational hardening
- Document restart behavior, webhook rotation, disable switch, troubleshooting, monitoring, and rollback.
- **Gate:** repeat tests after a restart, run a negative/security test suite, and deliver a final implementation report.

## Required test matrix
Automate tests for at least:
- Valid completion, error, approval-needed, cancellation, long-running, and nested sub-agent events.
- Repeated `session.idle` and status transitions do not create false success or duplicate messages.
- Concurrent runs are correctly attributed; parent/child IDs never cross.
- Invalid/missing webhook disables external delivery safely.
- HTTP success, timeout, 400/401/403/404, 429 with retry delay, 500/503, DNS/TLS error.
- Sensitive prompt/path/token/URL content is removed; `allowed_mentions` prevents unsolicited pings.
- Discord payload limits, Unicode, special characters, empty labels, very long task names.
- Queue overload, repeated failures, process restart, clean shutdown, and notification loop prevention.
- No changes to llama.cpp inference behavior, existing agent prompts, or MCP settings.

## Deliverables
Create or update these items, adapting paths to the actual repository:
1. Working OpenCode notification plugin or orchestrator integration and supporting modules.
2. Configuration template with safe defaults and a complete README/setup guide.
3. Automated unit and integration tests, plus a safe manual smoke-test command.
4. `docs/discord-notifications-architecture.md` explaining events, state transitions, privacy, retry/deduplication, and version-specific assumptions.
5. `docs/discord-notifications-operations.md` covering enable/disable, Discord webhook creation, secret handling, rotation, troubleshooting, and rollback.
6. A short final report with changed files, detected OpenCode version, supported/unsupported event types, tests run and results, remaining caveats, and any user action needed.

## Acceptance criteria
- Completion/failure/approval-needed notifications work for top-level agents with correctly attributed sessions.
- Child-agent notifications work if supported by verified APIs; otherwise the gap is clearly documented.
- No false success message is emitted solely because a session became idle.
- No webhook or sensitive research content is committed, printed, or transmitted in notices.
- A Discord outage does not interrupt local agent execution.
- Rate limits, retries, duplicates, and concurrent runs are handled and tested.
- Notifications can be disabled instantly by configuration, and existing OpenCode/llama.cpp settings remain intact.
- Tests pass and the approved real-webhook smoke test is verified, or clearly marked **blocked pending webhook approval**.

## Execution rules for the implementation agent
- Inspect before editing. Make incremental, reversible changes and preserve the user's current setup.
- Execute stages in order, reporting each stage's gate outcome. Fix failing tests before advancing.
- Do not claim a notification was delivered without an actual successful response and, where feasible, user confirmation of channel receipt.
- Never guess the local OpenCode API or fabricate tests/results.
- Ask only for genuinely missing secrets, target channel, or consequential approvals; complete mock-tested work without waiting.
- Do not deploy a publicly reachable service, install a Discord bot, or change network/firewall policy without explicit permission.
- Finish with exact enablement instructions tailored to the detected environment and a concise verification checklist.

## Reference documentation (verify against the installed version)
- OpenCode plugin configuration: https://opencode.ai/docs/plugins/
- OpenCode plugin event model (version-specific): https://opencode.ai/docs/zh-cn/plugins/
- OpenCode plugin RPC (only if needed): https://opencode.ai/docs/build/plugins/rpc/
- Discord webhook API: https://discord.com/developers/docs/resources/webhook
- Discord rate limits: https://discord.com/developers/docs/topics/rate-limits
- llama.cpp HTTP server: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md

**Start now with Stage 0 discovery, then implement the remaining stages as far as safely possible.**
