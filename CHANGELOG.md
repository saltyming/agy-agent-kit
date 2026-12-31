# Changelog

## 26.12.4 (contract 1) - 2026-12-31

**Five articles on authority and accountability.** Ships with slate-agent-kit v26.12.4.

- The manual limits approval to the work the user explicitly directs or accepts. Agents must trace approval to the user's words and identify their own decisions.
- The execution rule calls for checking the diff against the approved outcome, including new restrictions in prompts, tests and CI.
- The manual and eight standing rules now total 10,796 bytes. If your own rules cite the old articles, review those references after reinstalling. Start a new session to load the changes.

## 26.12.3 (contract 1) - 2026-12-14

**Faster Palette checks and staging.** Ships alongside claude-agent-kit 26.12.3, codex-agent-kit 26.12.3, kimi-agent-kit 26.12.3 and slate-agent-kit v26.12.3.

- Palette reuses dependency sets and common edits within each analysis. Up to four workers process independent documents while preserving the order of edits and diagnostics.
- A `Forbid` rule now matches across wrapped lines within a prose block. The checks template explains how Palette joins the lines with single spaces (Palette RFC-0008).
- Run the installer again to update the binaries and templates. The document format and MCP tool inputs stay the same.

## 26.12.2 (contract 1) - 2026-12-13

**The dispatch server is registered as `slate-dispatch`.** Ships alongside claude-agent-kit 26.12.2, codex-agent-kit 26.12.2, kimi-agent-kit 26.12.2 and slate-agent-kit v26.12.2 (slate RFC-0027).

- **Registered name (slate RFC-0027).** The installer registers the dispatch server as `slate-dispatch` in every harness; the binary `dispatch`, the release assets and the tool names (`dispatch_consult`, `dispatch_submit` and the rest) do not change. Antigravity registers it with `agy mcp add slate-dispatch`, and the approvals in `antigravity-cli/settings.json` are `mcp(slate-dispatch/<tool>)`. The rename comes from the Claude desktop app, which keeps the name `dispatch` for its own feature; every harness uses the one name.
- **Upgrading.** The next `install`, `configure` or `slate-setup mcp` run registers `slate-dispatch`, then unregisters `dispatch` and restores the approvals it wrote for that name, and keeps the `dispatch` binary; the summary shows `dispatch (registered as slate-dispatch from now on)`. A run that registers nothing (`install --binaries skip`) or fails before registering leaves `dispatch` registered for the next run. Your own references to the old tool names (hooks, permission entries, rules you wrote) are not changed.
- **Dispatch rule.** The rule says the server is registered as `slate-dispatch`.

## 26.12.1 (contract 1) - 2026-12-12

**palette can check a copy that holds only the documents.** Ships alongside claude-agent-kit 26.12.1, codex-agent-kit 26.12.1, kimi-agent-kit 26.12.1 and slate-agent-kit v26.12.1 (palette RFC-0007).

- **Link check modes (palette RFC-0007).** The palette server is built from [palette](https://github.com/saltyming/palette) 26.12.1. The checks document's `Settings` take `:Link check: all | documents`, and `palette check --link-check <mode>` and the lint tool's `link_check` input select the mode for one run, before the setting. In `documents`, P004 does not report a missing link target outside the places the document families occupy, so a project's build can check its documents without staging its source; a missing document, a missing anchor in a document and a link into `_palette/` are still reported. `all` stays the default, so a checkout still checks every link. The `checks.rst` template under `skills/palette-init/templates/` names the field.

## 26.12.0 (contract 1) - 2026-12-12

**palette comes from its own repository, searches a project's documents, checks what leaves staging short of the contract, runs a project's own rules, and the palette rule and skills keep staging the whole contract.** Ships alongside claude-agent-kit 26.12.0, codex-agent-kit 26.12.0, kimi-agent-kit 26.12.0 and slate-agent-kit v26.12.0 (slate RFC-0025, RFC-0026, ADR-0004; palette RFC-0001 to RFC-0006).

- **palette from its own repository (slate RFC-0025).** The palette server is built from [palette](https://github.com/saltyming/palette) 26.12.0, which slate pins as the submodule `shared/palette`; the binary is still `palette`, and the templates under `skills/palette-init/templates/` come from it, `checks.rst` among them. `--binaries build` builds palette through the checkout's submodule.
- **Search, related, read and summaries (palette RFC-0001).** The read tools `palette_search`, `palette_related` and `palette_read` find what bears on a question across records, sections, changeset edits, backlog items, state entries and glossary terms, follow their relations, and read a section as maintained or as staged, with no language model or embedding. The installer pre-approves every read tool the server reports, so `permissions.allow` gains three `mcp(palette/...)` rules, twelve in all. `palette_summarize` writes the agent's summary of a document or section with the digest of its text; P026 reports a stale one.
- **A project's own rules (palette RFC-0002, RFC-0004).** A committed checks document (`docs/checks.rst`) declares Forbid and Require rules and executable modules; a module runs only after you allow it with `palette allow <project> <module>`, tied to its declaration and sources, or under `palette check --run-modules` in a project's own build. P022 to P024 report an invalid declaration, a failed module and one not run.
- **Staging kept whole (palette RFC-0002, RFC-0004).** P018 reports "not yet implemented" in a maintained document (warning) or in changeset text (error); P019 an accepted record with unimplemented parts and no changeset; P020 a changeset of a withdrawn, rejected or superseded record; P021 a replace or delete edit that no longer fits its target. An edit written by `palette_changeset_edit` records the base of its target, and promotion refuses an edit whose target changed; P021 checks edits with a base by it and the rest by the sentences they drop, unless the checks document sets another mode.
- **License headers (palette RFC-0003).** The checks document's `License` section sets an SPDX expression that new documents start with; P025 reports a missing or different header, and `palette spdx` (`--fix`) or `palette_spdx` adds or corrects them.
- **Committed families (palette RFC-0005, RFC-0006).** The checks document's `Families` section lists where the committed families live, so a checkout without `_palette/` reads them instead of walking the tree, which no longer enters a nested repository; P027 reports a section that disagrees with the layout. `palette_init` writes the section and `palette_layout_set` keeps it in step.
- **Palette rule and skills (slate RFC-0026).** The rule takes staging as the contract and the source as evidence of what is implemented, names the new read tools for finding what bears on a decision first, and leaves `palette allow` and `palette revoke` to you. `palette-record` writes a changeset with each acceptance against all of staging, reads each target as staged, writes no unimplemented marker and answers P021 by rewriting the edit; `palette-resume` reports the staging rules' findings and modules not run; `palette-init` says the checks document is written and committed.
- **Corpus budget (slate ADR-0004).** This kit's byte ceiling in `validate.sh` is raised from 34000 to 36500 bytes, for the next rule text; the ceilings stay hard.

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
