---
trigger: always_on
description: "Antigravity Agent: Subagent Preferences"
---
<!-- agy-agent-kit-custom:subagent-prefs -->
# Subagent Preferences

> User-owned (`agy-agent-kit-custom:subagent-prefs`): uninstall and upgrade keep it. The configure step also writes the default model into the harness's own configuration; after editing the model by hand, run configure again.

## Level

**suggest**

`on-request` | `suggest` | `auto`

## Default model

****

Blank: the harness's default.

## Reasoning effort

****

Values: `low` | `medium` | `high` | `xhigh` | `max`, or blank for the model's default; Antigravity has no subagent default-model setting, so the model here is a value you pass to `define_subagent`.

## Notes

Free-form. Anything written here is a live rule.
