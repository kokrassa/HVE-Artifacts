---
name: task-plan
description: Initiates implementation planning based on user context or research documents - Brought to you by microsoft/hve-core. Use when asked to run task plan or invoke /task-plan.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\hve-core\task-plan.prompt.md
---

# Task Plan

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [Task Planner profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\hve-core\task-planner.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/task-plan` with natural-language context or named arguments.

Argument hint: `[research=...] [chat={true|false}]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `chat` | `true` |
| `research` | Follow the workflow's input rules. |

Original prompt: [hve-core\task-plan.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\hve-core\task-plan.prompt.md).

## Inputs

* {{chat}}: (Optional, defaults to true) Include conversation context for planning analysis.
* {{research}}: (Optional) Research file path from user prompt, open file, or conversation.

## Requirements

1. Use `{{research}}` when provided; otherwise check `.copilot-tracking/research/` for relevant files.
2. Accept user-provided context, attached files, or conversation history as sufficient input for planning.
3. Summarize planning outcomes including implementation plan files created and scope items deferred for future planning.
