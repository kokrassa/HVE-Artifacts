---
name: rpi
description: Autonomous Research-Plan-Implement-Review-Discover workflow for completing tasks - Brought to you by microsoft/hve-core. Use when asked to run rpi or invoke /rpi.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\hve-core\rpi.prompt.md
---

# RPI

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [RPI Agent profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\hve-core\rpi-agent.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/rpi` with natural-language context or named arguments.

Argument hint: `task=... [continue={1|2|3|all}] [suggest]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `task` | Follow the workflow's input rules. |
| `continue` | Follow the workflow's input rules. |
| `suggest` | Follow the workflow's input rules. |

Original prompt: [hve-core\rpi.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\hve-core\rpi.prompt.md).

## Inputs

These inputs provide explicit signals to the agent. When not provided, the agent infers intent from conversation context.

* {{task}}: (Required) Task description from user prompt or conversation context.
* {{continue}}: (Optional) Continue with suggested work items. Accepts a number (1, 2, 3), multiple numbers (1,2), or "all".
* {{suggest}}: (Optional) Trigger Phase 5 to discover and suggest next work items.

## Requirements

1. When `{{task}}` is provided, use it as the primary task description. When absent, infer the task from conversation context, attached files, or the currently open file.
2. When `{{continue}}` is provided, proceed directly to Phase 1 with the referenced suggested work items from the prior Phase 5 output.
3. When `{{suggest}}` is provided, proceed directly to Phase 5 to discover and present next work items.
4. Summarize completion with phases completed, iteration count, artifacts created, and final validation status.

## Conversation History Summarization and Compaction Requirements

The following must be included in the response from summarization and compaction.

* Make sure summarization includes that all state is managed through the .copilot-tracking folder files.
* Always include file paths for all of the Tracking Artifacts for this session.
* Indicate percent complete for each of the artifacts.
* Include the last Phase before compaction, steps of phase completed, in-progress step of phase, remaining steps of phase.
* Be sure to include executive details for each of the most recent findings from `Phase 4: Review`, assume these details are not stored anywhere.
* Must include all of the most recent follow up work items and their numbered order from `Phase 5: Discover`, assume these details are not stored anywhere.
