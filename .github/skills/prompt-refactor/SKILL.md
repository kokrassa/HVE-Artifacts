---
name: prompt-refactor
description: Refactors and cleans up prompt engineering artifacts through iterative improvement - Brought to you by microsoft/hve-core. Use when asked to run prompt refactor or invoke /prompt-refactor.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\hve-core\prompt-refactor.prompt.md
---

# Prompt Refactor

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [Prompt Builder profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\hve-core\prompt-builder.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/prompt-refactor` with natural-language context or named arguments.

Argument hint: `[promptFiles=...] [requirements=...]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `promptFiles` | Follow the workflow's input rules. |
| `requirements` | Follow the workflow's input rules. |

Original prompt: [hve-core\prompt-refactor.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\hve-core\prompt-refactor.prompt.md).

## Inputs

* (Optional) promptFiles - {{promptFiles}}: Existing target prompt file(s) for creation or modification. Defaults to the current open file or attached file.
* (Optional) requirements - {{requirements}}: Additional requirements or objectives.

## Prompt File(s) Requirements

1. Refactor the promptFiles with a focus on cleaning up instructions, consolidating instructions, removing confusing instructions, removing duplicate instructions or examples when they are not needed.
2. If user provided additional requirements in the conversation then be sure to also consider all of their requirements as well.

## Required Protocol

Follow all instructions in Required Phases, iterate and repeat Required Phases until promptFiles or related prompt file(s) meet the requirements.
