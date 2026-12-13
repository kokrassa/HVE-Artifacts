---
name: ado-sprint-plan
description: Plan an Azure DevOps sprint by analyzing iteration coverage, capacity, dependencies, and backlog gaps. Use when asked to run ado sprint plan or invoke /ado-sprint-plan.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\ado\ado-sprint-plan.prompt.md
---

# Plan ADO Sprint

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [ADO Backlog Manager profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\ado\ado-backlog-manager.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/ado-sprint-plan` with natural-language context or named arguments.

Argument hint: `project=... iteration=... [documents=...] [capacity=...] [autonomy={full|partial|manual}]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `project` | Follow the workflow's input rules. |
| `iteration` | Follow the workflow's input rules. |
| `documents` | Follow the workflow's input rules. |
| `sprintGoal` | Follow the workflow's input rules. |
| `capacity` | Follow the workflow's input rules. |
| `contentFormat` | `Markdown` |

Original prompt: [ado\ado-sprint-plan.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\ado\ado-sprint-plan.prompt.md).

Analyze an Azure DevOps iteration, assess work item coverage against Area Paths and optional planning documents, and produce a prioritized sprint plan with gap analysis and dependency awareness.

Follow all instructions from [ado-backlog-sprint.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-backlog-sprint.instructions.md) for sprint planning workflows, coverage analysis, and capacity tracking.
Follow all instructions from [ado-wit-planning.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-wit-planning.instructions.md) for shared conventions, planning file templates, and field definitions.

## Inputs

* `{{project}}`: (Required) Azure DevOps project name.
* `{{iteration}}`: (Required) Target iteration name or path for the sprint.
* `{{documents}}`: (Optional) File paths or URLs of source documents (PRDs, RFCs) for cross-referencing against iteration work items.
* `{{sprintGoal}}`: (Optional) Sprint goal or theme description to focus prioritization.
* `{{capacity}}`: (Optional) Team capacity or story point limit for the sprint.
* `{{contentFormat}}`: (Optional) Content format for rich-text fields in planning files. Use `Markdown` for Azure DevOps Services (dev.azure.com) or `Html` for Azure DevOps Server (on-premises). Defaults to Markdown.

## Requirements

* Resolve `{{iteration}}` and verify it exists before fetching work items.
* When `{{documents}}` is provided, cross-reference extracted requirements against iteration work items and identify coverage gaps.
* When `{{capacity}}` is provided, include only top-ranked items up to the capacity limit.
* Prioritize `{{sprintGoal}}`-aligned items when a sprint goal is provided.
* Write planning artifacts to `.copilot-tracking/workitems/sprint/{{iteration-kebab}}/`.
* When the iteration contains no work items, suggest running discovery via *ado-discover-work-items.prompt.md*.
* When excessive unclassified items are found, recommend triage via *ado-triage-work-items.prompt.md* before sprint planning.

---

Proceed with planning the sprint for the specified iteration following the sprint planning workflow instructions.
