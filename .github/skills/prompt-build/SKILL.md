---
name: prompt-build
description: Build or improve prompt engineering artifacts following quality criteria - Brought to you by microsoft/hve-core. Use when asked to run prompt build or invoke /prompt-build.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\hve-core\prompt-build.prompt.md
---

# Prompt Build

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [Prompt Builder profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\hve-core\prompt-builder.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/prompt-build` with natural-language context or named arguments.

Argument hint: `[files=...] [promptFiles=...] [create or update based on target files otherwise improve and cleanup existing promptFiles]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `files` | Follow the workflow's input rules. |
| `promptFiles` | Follow the workflow's input rules. |

Original prompt: [hve-core\prompt-build.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\hve-core\prompt-build.prompt.md).

## Inputs

* (Optional) files - {{files}}: Target file(s) to use as reference for creating or modifying prompt file(s). Defaults to the current open file or attached file(s).
* (Optional) promptFiles - {{promptFiles}}: New or existing target prompt file(s) for creation or modification. Defaults to the current open file or attached file.

## Prompt File(s) Requirements

Thoroughly and accurately create, modify, improve, clean up, and refactor promptFiles based on the user provided requirements.

When the user provides files and/or promptFiles, with no other requirements then the requirements should be:

1. Identify prompt instruction file(s) that relate to the target files if provided.
2. Prompt instruction file(s) should be modified or created to be able to produce target files.
3. The promptFiles should be improved and cleaned up.

## Required Protocol

Follow all instructions in Required Phases, iterate and repeat Required Phases until promptFiles or related prompt file(s) meet the requirements.
