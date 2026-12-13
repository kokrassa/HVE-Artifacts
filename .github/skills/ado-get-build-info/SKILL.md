---
name: ado-get-build-info
description: Retrieve Azure DevOps build information for a Pull Request or specific Build Number. Use when asked to run ado get build info or invoke /ado-get-build-info.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\ado\ado-get-build-info.prompt.md
---

# ADO Build Info & Log Extraction (Targeted or Latest PR Build)

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [ADO Backlog Manager profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\ado\ado-backlog-manager.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/ado-get-build-info` with natural-language context or named arguments.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `project` | Follow the workflow's input rules. |
| `pr` | Follow the workflow's input rules. |
| `build` | Follow the workflow's input rules. |
| `info` | `status` |

Original prompt: [ado\ado-get-build-info.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\ado\ado-get-build-info.prompt.md).

**MANDATORY**: Follow all instructions from [ado-get-build-info.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-get-build-info.instructions.md)

## Inputs

* {{project}}: Azure DevOps project name should be identified if not provided.
* {{pr}}: Pull request (number, ID, or generic terms "my pr", "current pr", etc) and can represent the [PR number].
* {{build}}: Build (number, ID, or generic terms "most recent", "current", "failed, etc) and can represent the [build ID].
* {{info}}: The type of information to retrieve along with considering the user's prompt.

---

If the user provided additional detail then be sure to include them when retrieving build information.

Proceed with build information retrieval by following the Required Protocol.
