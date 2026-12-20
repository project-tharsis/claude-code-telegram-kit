# Changelog

All notable changes to this project will be documented here.

The project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Relicense future releases from Apache-2.0 to MIT + NO CLAUDE License (`MITNC-1.0`, `LicenseRef-MITNC-1.0`) while keeping upstream third-party notices unchanged.

### Security

- Refresh the locked transitive `@hono/node-server` (`2.1.1` -> `2.1.6`, GHSA-rmxm-3fg6-px4f / GHSA-jpvv-r467-5p4w / GHSA-qv5m-9pm6-hqp3), `cross-spawn` (`7.0.6` -> `7.1.1`, GHSA-ghv9-86vm-4v8m / GHSA-m6qr-m48x-3xhh / GHSA-w3gc-668g-rf8f), and `hono` (`4.13.13` -> `4.13.16`, GHSA-4m76-xfj5-7975 / GHSA-h7mg-cq63-vhpq / GHSA-46wx-v44x-9hh2 / GHSA-4h7h-rv7c-7m2v / GHSA-3gg2-335m-rxc6) dependencies in `bun.lock` so `bun audit` passes cleanly.
- Upgrade `zod` from 3.25.76 to 4.6.7 in all three workspaces (GHSA-mrhx-c7xc-m3w5) and refresh the locked `body-parser` to 2.4.0 (GHSA-27r3-jxmh-p828), so `bun audit` is clean again. Hook contract schemas and their strict runtime validation are unchanged; the exported hook input types keep their previous optional-key shape.
- Align both MCP servers on TypeScript SDK 1.32.0 and refresh the locked `qs`, `ip-address`, `proxy-addr`, `fast-uri`, and `hono` dependencies to patched compatible versions. The workspace lockfile now matches both manifests for frozen installs.

### Fixed

- The public `examples/CLAUDE.md` template no longer leaks the deployment-specific `Claudio` identity or private formatting preference; it now contains only the generic Claude Code transport boundary.
- Memory review Stop hooks now wait boundedly for exact-turn Telegram delivery evidence because Claude Code runs matching Stop handlers in parallel; missing or mismatched evidence still fails closed.
- Memory review structured-output schemas now stay within Anthropic's supported JSON Schema subset while host validation retains the stricter bounds. Receipt v3 records only allowlisted attempt/failure telemetry, upgrades queued v2 receipts on first mutation, retries a proven transient isolated-review failure once, and terminalizes the second failure instead of leaving a stale queue forever.
- Root-asset upgrades now preserve an existing secure deployment-specific `activation.json` instead of overwriting it with the generic example; first installs still bootstrap the rendered template, unsafe existing files fail closed, the manifest records the exact preserved bytes, and post-read ownership/mode/link metadata is revalidated before acceptance.
- The isolated Memory reviewer now uses low Claude effort, a two-turn ceiling for structured-output completion, and a bounded 75-second generation timeout, leaving margin under the root worker's 90-second process boundary for real review prompts that exceeded the previous one-turn/45-second limits.

## [0.4.0] - 2026-08-25

### Added

- Managed Memory Harness v0.4: verified-delivery triggers, descriptor-anchored native-memory observation and provenance ledger, bounded isolated review, immutable proposal/receipt binding, idle-proof-gated managed apply, multi-file journaled rollback, and one-shot learning deltas.
- Claude Code compatibility preflight with a `2.1.196` floor, explicit `autoMemoryDirectory` authority, strict Stop payload validation, private atomic payload capture, and root activation gating.
- Default-off apply and learning-delta hooks. The model still receives no transport, review, or mutation tool; deterministic host code owns every trigger and write boundary.

### Changed

- Exact-SHA local installation and rollback now report `activation_required` after the atomic `current` switch; the fixed root-owned activator restarts only the configured service and verifies the selected SHA before declaring it active.
- Root assets now include `/usr/local/sbin/claude-runtime-activate`, its mode-0600 fixed configuration, and a systemd EnvironmentFile drop-in. Activation never mutates service-user release pointers: it injects a root-owned SHA/generation attestation, requires a new stable poller/renderer/control generation carrying that attestation, and writes an exclusive mode-0600 receipt. Failed activation requires an explicit unprivileged rollback followed by activation of the restored SHA.
- README prerequisites now precede installation, model guidance is identified as behavior rather than authority, and the Telegram-only rationale leads with the delivery primitives that make the target load-bearing.
- `examples/CLAUDE.md` now makes Telegram transport-transparent: Claude uses ordinary TUI-style assistant text, tools, and finals while the deterministic harness owns delivery and controls.

### Fixed

- `/usage` now falls back from an unavailable OAuth endpoint to a statusLine snapshot only while that snapshot is at most 15 minutes old, always labels its capture time, and hides older percentages entirely.
- OAuth usage credential-read rejections now enter the same five-minute cooldown as HTTP/network failures, so missing, malformed, or unsafe authority cannot cause immediate repeated `/usage` attempts.
- Session title task tracking now rejects terminal notifications whose supplied task ID and tool-use ID do not resolve to the same fork, preserving pending state instead of clearing the wrong route.
- Background task cancellation no longer leaves a Telegram bubble stuck at `Running`. Both a structured `killed` terminal and the deterministic `PostToolUse:TaskStop` hook consume only the exact task alias, stop its owner agent, and render `Background work · Stopped` without ingesting summary prose.
- `/usage` no longer presents stale percentages as current during an active quota window. It always shows structured reached-window/reset state; an explicit opt-in on-demand OAuth GET may add realtime bars, while 429/auth/network failure hides percentages instead of falling back to stale ones.
- Quota handling now prefers live structured `quotaLimits.resetsAt` over a typed generic StopFailure. A 250 ms grace lets the transcript watcher win, and the activation-attested queue sidecar restores future quota state and replies to later ordinary messages with the same quoted reset notice.
- Background disclosure no longer reports `Done` when only observed child agents have stopped. Claude's PostToolUse `status + agentId` now binds the originating tool route to task-only terminal notifications; the bubble shows `Finalizing…` until exact terminal parent-task authority is consumed.
- `/usage` no longer stalls behind a Claude Code quota/auth modal or a blocking-hook race. In an activation-attested service generation, the existing session-control MCP baselines secure existing transcript descriptors at EOF and consumes only fresh exact `/usage` enqueue appends, while the official Channel remains the sole Telegram poller. UserPromptSubmit becomes block-only for `/usage` in that runtime, so watcher/hook races and restarts cannot duplicate or replay replies; no mutation control enters the append rail.
- Claude runtime failures now produce one quoted deterministic notice instead of silent Channel stalls. Typed `StopFailure.error` is primary; because Claude Code 2.1.241 can surface background quota exhaustion only as a failed task notification plus a structured `isApiErrorMessage` transcript row, the exact consumed task route also gets a five-second bounded append watcher. Notices use only the fixed error enum and validated `quotaLimits.resetsAt`, dedupe per chat/error incident, never ingest provider prose, and never retry an unknown Telegram outcome. When a typed rate-limit event lacks reset metadata, the renderer may enrich it from the private, secure `statusLine.rate_limits` snapshot only if at least one subscription window is exactly exhausted; multiple exhausted windows use the latest reset, and stale, unsafe, expired, or non-exhausted snapshots keep the generic notice. Failed notifications also clear automatic-title task deferral.
- Forked subagents now keep one quoted background-status bubble after the parent final. Official `SubagentStart`/`SubagentStop` and nested tool hooks update it only on real lifecycle events, showing bounded agent type plus the latest sanitized action without timer polling, model-generated check-ins, transcript tails, or subagent final text. Later direct turns no longer retire still-active background disclosure, and an authority-bound completion turn can route a verified downstream subagent without exposing its own foreground tools.
- MarkdownV2 delivery now escapes literal single tildes from GFM text nodes, so ranges such as `5.5~6.5` remain plain text while real `~~strikethrough~~`, inline code, and link destinations preserve their intended semantics.
- Completed Claude background tasks now recover the original Telegram destination from the exact `session_id + tool_use_id` observed on an authority-bound turn. Their internal `task-notification` turn consumes that route at most once and owns no foreground progress, typing, artifact, or reaction rail; a verified downstream subagent phase may create bounded descendant routes and status disclosure. Unused routes expire after six hours. Automatic titles defer while a forked task lacks a completed notification, avoiding active-session `/rename` collisions.
- Automatic session titles now use the Stop command hook only to schedule a fixed broker job. PID 1 injects the root-owned OAuth EnvironmentFile into the exact title unit; the root helper passes only allowlisted auth to a dedicated service-user worker, which reads the exact JSONL, runs one isolated Haiku title call, applies zero-turn `/rename`, and requires exact readback. Final delivery never waits for the job. First proven generation/parse failure may retry once after persisted backoff; second-attempt, legacy, rename, readback, lock, and ambiguous failures remain terminal.
- Activation state now uses its own `/run/claude-code-telegram-activation` namespace, so tmpfiles never changes the control broker socket directory's `0755` traversal authority.
- Bare `/resume` now lists recent sessions; `/resume N` selects one, while `/sessions` remains a compatibility alias and is no longer advertised.

### Security

- Isolated Claude CLI timeouts now create detached process groups, kill all descendants on timeout, and reap the direct worker in both the unprivileged Bun runner and root helper.
- Receipt schema v2 binds the exact bounded snapshot digest; proposal records bind session, prompt, release, assistant digest, native watermark, and snapshot digest before any model call or apply.
- Native-memory writes remain default-off, managed-topic-only, full-inventory optimistic CAS under exact Stop idle authority, and journal every before image. Recovery preserves unknown external bytes and requires caller-supplied memory-root authority.
- Root activation executes the compatibility checker from an exact-commit root-owned pinned file descriptor before writing generation state or restarting the service.

## [0.3.0] - 2026-08-21

### Added

- Deterministic pre-LLM Telegram controls: `/usage`, `/sessions`, `/resume N`, `/reset`, `/rename NAME`, and `/model`. Destructive controls are private-chat only, confirmation challenges are action/session bound and single-use, and handled control commands never reach the model.
- Session catalog and exact-session resume with bounded metadata-only titles. `/rename NAME` creates a permanent user-owned title, while the first meaningful Stop can generate one validated Haiku title through Claude's official zero-turn local `/rename --resume` path.
- Compact one-time `/model` reply keyboard with four model choices plus deterministic Cancel, root-owned `ANTHROPIC_MODEL` persistence, exact process-environment readback, and optional per-chat Telegram command menus.
- Hermes-style tool progress with configurable `safe`/`all`/`verbose` disclosure, full parent/subagent step visibility, bounded code/path/query previews, credential redaction, sustained typing, deterministic completion state, and no tool-output leakage.
- Deterministic `/usage` from Claude's documented private `statusLine.rate_limits` snapshot, plus quoted runtime authentication-failure delivery from the exact trusted transcript append.
- Successful Claude `Artifact` results can send up to four quoted documents after the canonical final text. Discovery scans the bounded transcript tail. Files are sent one at a time with size-aware timeouts; no registration or file-send tool exists.
- Broker Protocol v2 and Session Control Protocol v5 add exact current-session identity to reset, plus systemd socket activation, service hardening, and an exact-commit root-asset installer with rollback.

### Changed

- Final Telegram delivery is now Stop-owned and deterministic: Claude returns canonical Markdown, the internal hook sends it exactly once, proven oversized local replies request one shorter replacement, and uncertain outcomes are never retried.
- Fresh reset bootstrap is prompt-free and non-modal. A `SessionStart` command hook, exact UUID/process checks, the official Channel poller, renderer/control workers, and restored `--continue` unit state jointly prove readiness.
- Rich delivery canonicalizes GFM through mdast before `sendRichMessage`, preserving literal markers while retaining valid emphasis, code, links, tables, and Telegram underline.
- Rich delivery recognizes CJK-adjacent emphasis and inserts only the boundary spaces required by the downstream standard CommonMark parser.
- Slash-control replies use concise Telegram HTML hierarchy, escaped titles, code-formatted commands/values, honest metadata-only title fallbacks, and no exposed UUID/path internals.
- Progress remains fully visible until Telegram's 4096-character wire limit instead of folding after eight steps; shell commands use a bounded one-line block and Skill calls name the loaded Skill.
- Each progress bubble selects one stable Claude-style spinner/completion verb pair for the turn, such as `Brewing…` → `Brewed`; Telegram marks the header with `✦`/`✓` and separates it from the tool steps.
- Spinner pairs use only Claude Code active verbs whose completion form reads unambiguously as finished work; `Tinkering…` → `Tinkered` replaces the generic `Working…` pair.
- Long Bash previews remove a simple leading `cd <dir> &&` wrapper, then retain the command head and target tail with a middle ellipsis.
- Monorepo packages and both MCP server identities advance to `0.3.0`.

### Security

- The unprivileged control MCP no longer executes `sudo`, `systemd-run`, caller-selected helper/config paths, service names, unit names, or arbitrary privileged argv. It can only write bounded requests to a mode-`0600`, non-root-service-user-owned Unix socket.
- The root broker verifies `SO_PEERCRED`, strict JSON types/keys, fixed paths and argv, socket deadlines, helper capabilities, 12 mutations per minute, and at most four concurrent helper jobs. UID `0` service identities are rejected.
- Root helper operations use absolute `/usr/bin/systemctl`, bounded timeouts, and exact supplied old/new session identities; rollback authority is never inferred from transcript mtimes.
- Root idempotency receipts expire after 30 days and fail closed at 4096 entries.
- The dead `bind_command`, `list_sessions`, and `resume_session` MCP surfaces are removed; `dispatch_command` is the sole deterministic control router.
- The legacy hidden `send_reply` direct-call surface and reservation path are removed; the renderer accepts only its five declared hook tools.
- Artifact delivery anchors every directory and file through trusted directory descriptors, requires same-UID private regular files, rejects links/writable/nested/oversized paths, bounds reads and aggregate memory, and never retries an unknown upload outcome.
- The legacy model-facing `schedule_session_reset` surface is removed. Confirmed `/reset` remains exclusively on the deterministic pre-LLM path.
- Telegram authority parsing accepts only exact direct Channel envelopes, rejects malformed or duplicate authority attributes, and keeps recipient allowlisting independent from transcript discovery.

### Fixed

- Runtime auth failures now stop typing/progress and produce one quoted recovery message without credential preflight, storage, background polling, or expiry-warning policy.
- Model switching and rollback wait for the Claude CLI, official poller, renderer, and control workers instead of treating systemd `active` as readiness.
- Renderer sends quote the inbound message by default across Rich, MarkdownV2, plain-text fallback, controls, and Artifact documents.
- Text and control sends use a 10-second timeout; Artifact documents use a bounded size-aware budget and reactions retain the 3-second bound. Only typed uncertain outcomes preserve `👀`; proven local/permanent failures finalize `👎`.
- Rich capability `404` responses use a 30-minute cooldown rather than permanently disabling Rich delivery for the process.
- The official `plugin:telegram:telegram` Channel source binds correctly while prefix/suffix variants continue to fail closed.
- Control commands no longer create progress bubbles that a reset/restart cannot close, and subagent disclosure no longer exposes underlying commands or private paths.
- Automatic title hooks keep exact session/transcript authority while allowing Claude's tool cwd to change during the turn.
- Finals above the semantic 100,000-character limit now close progress and enter the existing one-retry shorter-answer path instead of being swallowed by hook validation.
- `bind_turn` now advertises its optional transcript authority, and example hook inputs are contract-checked against every renderer tool declaration.
- Read/Edit/Write-family progress previews show filenames rather than absolute paths.
- Version checks now require a dated Changelog heading matching the package/server/lock version.
- Regression tests cover root config, receipts, helper recovery, descriptor cleanup, Artifact IDs, Unicode boundaries, version drift, and exact release extraction.

### Upgrade notes

- The `0.2.0` direct helper environment (`CLAUDE_SESSION_RESET_HELPER` and `CLAUDE_SESSION_RESET_CONFIG`) is no longer part of the unprivileged MCP configuration.
- Deploy the exact `v0.3.0` user release, then run `scripts/install_root_assets.py` from that exact tagged checkout to install the root broker/helper, socket/template units, and Claude service hardening. Verify the root manifest and destination hashes before restart.
- Enable `claude-code-control.socket`, reload systemd, restart the Claude service, and verify Broker Protocol v2 / Session Control Protocol v5 capabilities plus `NoNewPrivileges=yes`, an empty effective capability set, one official poller, and both sidecars.
- Roll back root assets before the user release when returning to `0.2.0`; otherwise its direct privileged control path is correctly blocked by `NoNewPrivileges`.

## [0.2.0] - 2026-08-18

### Added

- Telegram processing reaction lifecycle: official-channel `👀` acknowledgement and deterministic renderer `👍`/`👎` finalization.
- Confirmed `/reset` acceptance replaces `👀` with `👍` before the reset job is scheduled.
- Required inbound `message_id` on `send_reply` so final reactions target the exact triggering message.

### Changed

- Monorepo and MCP server versions advance to `0.2.0`.
- All Telegram Bot API clients reject redirects, cap JSON responses at 64 KiB, and reject lossy numeric message IDs.

## [0.1.0] - 2026-08-18

### Added

- Canonical raw-Markdown Telegram renderer with deterministic Rich Message and MarkdownV2 routing.
- Approval-gated session-control MCP with direct Telegram acknowledgements and durable reset idempotency.
- Root-owned, fail-closed Claude Code session reset helper with rollback to the previous session.
- Exact-SHA versioned local installation, atomic activation, and rollback tooling.
- Public-tree privacy checks, strict TypeScript, Python 3.11/3.12 CI, dependency audit, and OSS governance files.
