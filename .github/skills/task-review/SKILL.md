---
name: task-review
description: Initiates implementation review based on user context or automatic artifact discovery - Brought to you by microsoft/hve-core. Use when asked to run task review or invoke /task-review.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\hve-core\task-review.prompt.md
---

# Task Review

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [Task Reviewer profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\hve-core\task-reviewer.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/task-review` with natural-language context or named arguments.

Argument hint: `[plan=...] [changes=...] [research=...] [scope=...]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `chat` | `true` |
| `plan` | Follow the workflow's input rules. |
| `changes` | Follow the workflow's input rules. |
| `research` | Follow the workflow's input rules. |
| `scope` | Follow the workflow's input rules. |

Original prompt: [hve-core\task-review.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\hve-core\task-review.prompt.md).

## Inputs

* {{chat}}: (Optional, defaults to true) Include conversation context for review analysis.
* {{plan}}: (Optional) Implementation plan file path.
* {{changes}}: (Optional) Changes log file path.
* {{research}}: (Optional) Research file path.
* {{scope}}: (Optional) Time-based scope such as "today", "this week", or "since last review".

## Requirements

1. Resolve review scope using this priority: explicitly provided inputs, attached or open files, time-based scope from `{{scope}}`, then artifacts since the last review log.
2. When `{{chat}}` is true, extract artifact references and context from the conversation history.
3. Summarize findings with severity counts, review log path, and recommended next steps.
