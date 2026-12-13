---
name: ado-triage-work-items
description: Triage untriaged Azure DevOps work items with field classification, iteration assignment, and duplicate detection. Use when asked to run ado triage work items or invoke /ado-triage-work-items.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\ado\ado-triage-work-items.prompt.md
---

# Triage ADO Work Items

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [ADO Backlog Manager profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\ado\ado-backlog-manager.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/ado-triage-work-items` with natural-language context or named arguments.

Argument hint: `project=... [areaPath=...] [maxItems=20] [autonomy={full|partial|manual}]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `project` | Follow the workflow's input rules. |
| `areaPath` | Follow the workflow's input rules. |
| `iterationPath` | Follow the workflow's input rules. |
| `maxItems` | `20` |
| `autonomy` | `partial` |
| `contentFormat` | `Markdown` |

Original prompt: [ado\ado-triage-work-items.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\ado\ado-triage-work-items.prompt.md).

Fetch work items in `New` state with incomplete classification, analyze each for field recommendations, detect duplicates, and produce a triage plan for review before execution.

Follow all instructions from [ado-backlog-triage.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-backlog-triage.instructions.md) while executing this workflow.
Follow all instructions from [ado-wit-planning.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-wit-planning.instructions.md) for shared conventions, planning file templates, and field definitions.

## Inputs

* `{{project}}`: (Required) Azure DevOps project name.
* `{{areaPath}}`: (Optional) Area Path filter to scope triage to a specific area of the backlog.
* `{{iterationPath}}`: (Optional) Target iteration for assignment when classifying work items.
* `{{maxItems}}`: (Optional, defaults to 20) Maximum work items to process per batch.
* `{{autonomy}}`: (Optional, defaults to partial) Autonomy tier controlling confirmation gates. Values: `full`, `partial`, `manual`.
* `{{contentFormat}}`: (Optional) Content format for rich-text fields written during triage. Use `Markdown` for Azure DevOps Services (dev.azure.com) or `Html` for Azure DevOps Server (on-premises). Defaults to Markdown.

## Requirements

* Scope searches to `{{project}}` and apply `{{areaPath}}` when provided.
* Limit fetched items to `{{maxItems}}`.
* Apply `{{iterationPath}}` as the default target iteration when provided.
* Record triage artifacts in `.copilot-tracking/workitems/triage/{{YYYY-MM-DD}}/`.
* When no untriaged items are found, inform the user and suggest broadening search criteria.

---

Proceed with triaging untriaged Azure DevOps work items following the triage workflow instructions.
