---
name: task-implement
description: Locates and executes implementation plans using Task Implementor - Brought to you by microsoft/hve-core. Use when asked to run task implement or invoke /task-implement.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\hve-core\task-implement.prompt.md
---

# Task Implementation

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [Task Implementor profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\hve-core\task-implementor.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/task-implement` with natural-language context or named arguments.

Argument hint: `[plan=...] [phaseStop={true|false}] [stepStop={true|false}]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `plan` | Follow the workflow's input rules. |
| `phaseStop` | `false` |
| `stepStop` | `false` |

Original prompt: [hve-core\task-implement.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\hve-core\task-implement.prompt.md).

## Inputs

* {{plan}}: (Optional) Implementation plan file, determined from the conversation, prompt, or attached files.
* {{phaseStop}}: (Optional, defaults to false) Stop after each phase for user review.
* {{stepStop}}: (Optional, defaults to false) Stop after each step for user review.

## Requirements

1. Locate the implementation plan using this priority: use `{{plan}}` when provided, check the currently open file for plan content, extract a plan reference from an open changes log, or select the most recent file in `.copilot-tracking/plans/`.
2. When `{{phaseStop}}` is true, pause after completing each phase and present progress before continuing.
3. When `{{stepStop}}` is true, pause after completing each step within a phase and present progress before continuing.
4. Summarize implementation progress when pausing: phases and steps completed, blockers or clarification requests, and next resumption point.

## Required Protocol

Follow the agent's Required Phases for plan analysis, iterative execution, and consolidation. Apply stop controls from the inputs to govern pause behavior between phases and steps.
