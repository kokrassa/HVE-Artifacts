---
name: ado-discover-work-items
description: Discover Azure DevOps work items through user-centric queries, artifact-driven analysis, or search-based exploration. Use when asked to run ado discover work items or invoke /ado-discover-work-items.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\ado\ado-discover-work-items.prompt.md
---

# Discover ADO Work Items

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [ADO Backlog Manager profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\ado\ado-backlog-manager.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/ado-discover-work-items` with natural-language context or named arguments.

Argument hint: `project=... [documents=...] [searchTerms=...]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `project` | Follow the workflow's input rules. |
| `documents` | Follow the workflow's input rules. |
| `searchTerms` | Follow the workflow's input rules. |
| `areaPath` | Follow the workflow's input rules. |
| `iterationPath` | Follow the workflow's input rules. |
| `autonomy` | `partial` |
| `contentFormat` | `Markdown` |

Original prompt: [ado\ado-discover-work-items.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\ado\ado-discover-work-items.prompt.md).

Classify the discovery path based on user intent, execute the appropriate discovery workflow, assess similarity against existing work items, and produce planning files. Three discovery paths are supported: user-centric queries (Path A), artifact-driven analysis from documents (Path B), and search-based exploration (Path C).

Follow all instructions from [ado-wit-discovery.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-wit-discovery.instructions.md) while executing this workflow.
Follow all instructions from [ado-wit-planning.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-wit-planning.instructions.md) for shared conventions, planning file templates, and field definitions.

## Inputs

* `{{project}}`: (Required) Azure DevOps project name.
* `{{documents}}`: (Optional) Document paths for artifact-driven analysis. Triggers Path B when provided.
* `{{searchTerms}}`: (Optional) Keywords for search-based discovery. Triggers Path C when provided without documents.
* `{{areaPath}}`: (Optional) Area Path filter to scope discovery.
* `{{iterationPath}}`: (Optional) Iteration Path filter to scope discovery.
* `{{autonomy}}`: (Optional, defaults to partial) Autonomy tier controlling confirmation gates during handoff review. Values: `full`, `partial`, `manual`.
* `{{contentFormat}}`: (Optional) Content format for rich-text fields in planning files. Use `Markdown` for Azure DevOps Services (dev.azure.com) or `Html` for Azure DevOps Server (on-premises). Defaults to Markdown.

## Requirements

* Classify the discovery path before executing any searches or document parsing.
* Scope all searches to `{{project}}` and apply `{{areaPath}}` and `{{iterationPath}}` filters when provided.
* Path B produces planning artifacts in `.copilot-tracking/workitems/discovery/{{scope-name}}/` including *artifact-analysis.md*, *work-items.md*, and *handoff.md*. Use `{{contentFormat}}` for fenced code block annotations in *work-items.md* multi-line field values. When input contains formal PRD or requirements documents, the orchestrator routes to `AzDO PRD to WIT` instead of this path.
* Paths A and C produce a *planning-log.md* and a conversational summary without creating a handoff.
* Discovery does not execute work item operations. The handoff is presented for review before any execution occurs.
* When neither documents nor search terms are provided and user intent is unclear, ask for clarification before proceeding.

---

Proceed with discovering Azure DevOps work items following the discovery workflow instructions.
