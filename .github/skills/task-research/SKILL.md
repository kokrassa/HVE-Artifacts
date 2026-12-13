---
name: task-research
description: Initiates research for implementation planning based on user requirements - Brought to you by microsoft/hve-core. Use when asked to run task research or invoke /task-research.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\hve-core\task-research.prompt.md
---

# Task Research

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [Task Researcher profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\hve-core\task-researcher.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/task-research` with natural-language context or named arguments.

Argument hint: `topic=... [chat={true|false}]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `chat` | `true` |
| `topic` | Follow the workflow's input rules. |

Original prompt: [hve-core\task-research.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\hve-core\task-research.prompt.md).

## Inputs

* {{chat}}: (Optional, defaults to true) Include conversation context for research analysis.
* {{topic}}: (Required) Primary topic or focus area, from user prompt or inferred from conversation.

## Requirements

1. When chat is enabled, incorporate conversation context to refine research scope and identify implicit constraints.
2. Scope research to the provided topic, including related files, patterns, and external references.
3. Evaluate implementation alternatives and select a recommended approach with evidence-based rationale.
4. Produce a consolidated research document at the standard tracking location for handoff to implementation planning.
