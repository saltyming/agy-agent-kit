# Changelog

## 26.10.2 (contract 1) - 2026-10-17

**An approval and a correction reach only what they name, Korean answers use 해요체, a document that disagrees with the source is a discrepancy, and a decision a consultation informs waits for its reply.** Ships alongside claude-agent-kit 26.10.2, codex-agent-kit 26.10.2, kimi-agent-kit 26.10.2 and slate-agent-kit v26.10.2 (slate ADR-0003).

- **§ 4 (4).** An approval reaches what the user saw and named, with the work that scope needs (§ 3); an item the user did not see, a sibling record or a later one of the same kind, needs its own.
- **§ 7 (4).** A correction reaches the decision it names and decisions of the same kind; it does not move the how/what line in (3), and a correction about how is no licence over what.
- **§ 18.** Korean uses the polite informal register (`해요`, `예요`); formal (`합니다`) or casual (banmal) endings only when the user asks in the conversation. The test names a `합니다` ending the user did not ask for.
- **Palette rule.** An edit made outside the palette tools, by hand or by script, is linted (`palette_lint`, or `palette check`) before it is reported as done. A contract a document states and the source disagreeing is a discrepancy for the state, resolved only on the user's decision; a drifted citation of a source location is a clarification, corrected in place.
- **Consult rule.** The agent puts no decision to the user that a consultation was submitted to inform until its reply is read, or its failure or cancellation reported.

## 26.10.1 (contract 1) - 2026-10-14

**First release: the Antigravity kit.** Ships alongside claude-agent-kit 26.10.1, codex-agent-kit 26.10.1, kimi-agent-kit 26.10.1 and slate-agent-kit v26.10.1 (slate RFC-0023).

- **Manual and rules.** `AGENTS.md` (the constitution, § 1 to § 21) installs to `~/.gemini/config/AGENTS.md`; the rule files and the five prefs files install to `~/.gemini/config/rules/`, each opening with the YAML frontmatter Antigravity requires there (`trigger: always_on`, a quoted `description`), followed by the kit signature. The surface rule says how Antigravity loads them, that `~/.gemini/config` is shared with the Antigravity application, that agy has no native advisor and no read-only subagent, and that `run_command` leaves a long command running in the background and notifies the session when it exits, which is how a dispatch run is waited on.
- **Servers.** `dispatch` and `palette` are registered through `agy mcp add` in `~/.gemini/config/mcp_config.json` with `SLATE_HARNESS=agy` and the state home; `permissions.allow` in `~/.gemini/antigravity-cli/settings.json` pre-approves `dispatch_consult`, `dispatch_status`, `dispatch_list`, `dispatch_logs`, `dispatch_backends` and the palette read tools, as `palette --read-only-tools` lists them, as `mcp(<server>/<tool>)` rules. Consultation goes to codex or claude; agy itself is an execution backend of dispatch (`backend: agy`) and not a consultation backend. Both servers answer Antigravity's `server/discover` request, which it sends before `initialize`, with `-32601 Method not found` and then serve the standard handshake.
- **Installer.** `slate-setup` keeps the kit's manifest, backups and the servers' state under `~/.gemini/slate-agent-kit`; `--home` accepts only `~/.gemini`, because agy has no home override (set `HOME` instead). User-owned files (`-custom:` signatures) survive upgrade and uninstall; a custom rule placed in the rules folder receives the frontmatter block so Antigravity loads it.
