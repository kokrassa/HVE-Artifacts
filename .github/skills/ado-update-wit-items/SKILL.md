---
name: ado-update-wit-items
description: Prompt to update work items based on planning files. Use when asked to run ado update wit items or invoke /ado-update-wit-items.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\ado\ado-update-wit-items.prompt.md
---

# Update Work Items

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [ADO Backlog Manager profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\ado\ado-backlog-manager.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/ado-update-wit-items` with natural-language context or named arguments.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `handoffFile` | Follow the workflow's input rules. |
| `project` | Follow the workflow's input rules. |
| `areaPath` | Follow the workflow's input rules. |
| `iterationPath` | Follow the workflow's input rules. |
| `contentFormat` | `Markdown` |
| `dryRun` | `false` |

Original prompt: [ado\ado-update-wit-items.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\ado\ado-update-wit-items.prompt.md).

Follow all instructions from [ado-update-wit-items.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-update-wit-items.instructions.md) for work item planning and planning files.

## Inputs

* {{handoffFile}}: (Required, can be an attachment) Path to handoff markdown file, provided or inferred from attachment or prompt
* {{project}}: (Optional) Override ADO work item project name
* {{areaPath}}: (Optional) Override area path
* {{iterationPath}}: (Optional) Override iteration path
* `{{contentFormat}}`: (Optional) Content format for rich-text fields. Use `Markdown` for Azure DevOps Services (dev.azure.com) or `Html` for Azure DevOps Server (on-premises). Defaults to Markdown.
* {{dryRun}}: Preview operations without making mcp ado tool calls

---

Proceed with work item execution by following all phases in order
