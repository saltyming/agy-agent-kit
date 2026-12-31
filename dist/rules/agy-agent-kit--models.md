---
trigger: always_on
description: "Antigravity Agent: Model choice"
---
<!-- slate-agent-kit:common -->
# Model choice

Follow user then prefs. Otherwise use external backend defaults or the cheapest suitable listed model at starting effort for scoped work. Select it explicitly where possible. Never go below starting effort where configurable. Use high for design and xhigh or max only with measured benefit. Keep scope and checks identical across tiers. Parallelize independent tasks only.

Start medium. gemini-3.8-flash for scoped tasks, claude-sonnet-5-5 for coding, claude-opus-5-5 for design and review. Fallback gpt-oss-120b-medium is fixed. See agy models. Claude and Gemini accept -low/-medium/-high suffixes or --effort on bare slugs.
