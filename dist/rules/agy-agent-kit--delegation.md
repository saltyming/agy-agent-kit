---
trigger: always_on
description: "Antigravity Agent: Work Leaving the Session"
---
<!-- slate-agent-kit:common -->
# Work Leaving the Session

Subagents, consultation (`agy-agent-kit--consult.md`) and dispatch (`agy-agent-kit--dispatch.md`), each judged for value (§ 7) and used at its level (§ 8): `on-request` acts only when asked; `suggest` proposes in one line and waits; `auto` applies § 7, acts, and says in one line what was started, on which model and why.

- Subagents are the harness's delegates: read-only ones inspect, search or summarize; write-capable ones edit; an unknown kind is write-capable. Consultation asks for an opinion and writes nothing. Dispatch hands a self-contained, write-capable step to an external agent that runs asynchronously. Skills, commands and workflows bypass no article. When the harness lacks a mechanism safe delegation needs, say so; do not improvise one.
- A delegate saves the leader's context and costs the user models, quota and time, returning a result without its reasoning. It helps when work splits into independent parts with a stable shared contract, or when one bounded lookup would flood the context. Work stays in-session when sequential, tightly coupled, small, assigned to the leader by a document, or when the user is waiting for the leader's own answer. At `auto`, state in one line before starting how many delegates, which model, what each does and which files each writes; at `suggest`, say the same and wait. Which model and effort a delegate runs on: `agy-agent-kit--models.md`.
- Write the shared contracts (public types, schemas, migration order, shared tests) before delegating; one writer per file (§ 14). One prompt over many inputs needs a tight template. A prompt is self-contained: files owned, expected output, what success looks like, settled decisions as constraints, what must not be done, the operating envelope (§ 9), and whether it may delegate in turn (§ 15); a nested delegate counts toward the count and files the leader stated. A delegate cannot watch a long-running process; have it write a log, a results file or an exit-code file. Implementation work never goes to a read-only delegate.

---

## Antigravity delegation surfaces

- `define_subagent` and `invoke_subagent` start a write-capable delegate (a tools allowlist narrows what it may call but is not a read-only kind); `manage_subagents` lists and stops them. A delegate runs on the model its definition names, else on the session's model. A read-only opinion goes through `dispatch_consult`.
- A delegate can start subagents of its own (§ 15).
- Do not simulate delegation with background `run_command` shells or nested `agy` calls.
