---
name: ado-add-work-item
description: Create a single Azure DevOps work item with conversational field collection and parent validation. Use when asked to run ado add work item or invoke /ado-add-work-item.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\ado\ado-add-work-item.prompt.md
---

# Add ADO Work Item

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [ADO Backlog Manager profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\ado\ado-backlog-manager.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/ado-add-work-item` with natural-language context or named arguments.

Argument hint: `project=... [type={Epic|Feature|UserStory|Bug|Task}] [title=...]`.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `project` | Follow the workflow's input rules. |
| `type` | Follow the workflow's input rules. |
| `title` | Follow the workflow's input rules. |
| `parentId` | Follow the workflow's input rules. |
| `areaPath` | Follow the workflow's input rules. |
| `iterationPath` | Follow the workflow's input rules. |
| `contentFormat` | `Markdown` |

Original prompt: [ado\ado-add-work-item.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\ado\ado-add-work-item.prompt.md).

Create a single work item through conversational field collection, validate parent hierarchy, and log the result. Use interaction templates from [ado-interaction-templates.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-interaction-templates.instructions.md) for description formatting.

Follow all instructions from [ado-wit-planning.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-wit-planning.instructions.md) for field definitions and shared conventions.
Follow all instructions from [ado-interaction-templates.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-interaction-templates.instructions.md) for work item description and comment templates.

## Inputs

* `{{project}}`: (Required) Azure DevOps project name.
* `{{type}}`: (Optional) Work item type: Epic, Feature, User Story, Bug, Task. When not provided, present options during field collection.
* `{{title}}`: (Optional) Work item title. When not provided, prompt during field collection.
* `{{parentId}}`: (Optional) Parent work item ID for hierarchy linking.
* `{{areaPath}}`: (Optional) Area Path for the new work item.
* `{{iterationPath}}`: (Optional) Iteration Path for the new work item.
* `{{contentFormat}}`: (Optional) Content format for rich-text fields. Use `Markdown` for Azure DevOps Services (dev.azure.com) or `Html` for Azure DevOps Server (on-premises). Defaults to Markdown.

## Required Steps

The workflow proceeds through five steps: resolve project context, select work item type, collect fields conversationally, validate parent hierarchy, then create the work item and log the result.

### Step 1: Resolve Project Context

Establish the target project and verify access before proceeding.

1. Call `mcp_ado_core_get_identity_ids` to establish authenticated user context.
2. Verify `{{project}}` is accessible. When inaccessible, report the error and prompt for correction.
3. When `{{areaPath}}` or `{{iterationPath}}` is not provided, retrieve available paths via `mcp_ado_work_list_team_iterations` or similar retrieval calls for context.

### Step 2: Select Work Item Type

Determine the work item type for creation.

1. When `{{type}}` matches a valid type (Epic, Feature, User Story, Bug, Task), use it directly.
2. When `{{type}}` is not provided, present the available types and ask the user to select one.
3. Record the selected type for field collection in the next step.

### Step 3: Collect Fields

Gather field values through conversation using the interaction template for the selected work item type.

1. When `{{title}}` is not provided, prompt the user for a title.
2. Collect the description using the appropriate interaction template format for the selected type. Select the Markdown or HTML template variant from [ado-interaction-templates.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-interaction-templates.instructions.md) based on `{{contentFormat}}`.
3. For optional fields not provided through inputs (Priority, Severity for bugs, Tags, Assigned To), ask the user whether they want to supply values.
4. Merge provided inputs with conversationally collected values.

### Step 4: Validate Parent Hierarchy

Verify parent-child relationships are valid before creation.

1. When `{{parentId}}` is provided, fetch the parent work item via `mcp_ado_wit_get_work_item` and verify the hierarchy is valid:
   * Features require an Epic parent.
   * User Stories require a Feature parent.
   * Tasks and Bugs can be children of User Stories or Features.
2. When the hierarchy is invalid, warn the user and suggest corrections or alternative parent items.
3. When `{{parentId}}` is not provided and the selected type is Feature, User Story, Task, or Bug, ask the user if they want to link to a parent item.

### Step 5: Create and Log

Submit the work item to Azure DevOps and record the result.

1. When `{{parentId}}` is provided and valid, call `mcp_ado_wit_add_child_work_items` to create the item as a child of the parent.
2. When no parent is specified, call `mcp_ado_wit_create_work_item` with the collected fields (title, description, type, Area Path, Iteration Path, Priority, Tags, and any additional fields). Set the `format` parameter to `{{contentFormat}}` for Description, Acceptance Criteria, and Repro Steps fields.
3. On success, extract the work item ID and URL from the response and confirm creation with the user.
4. Create or append to a tracking artifact in `.copilot-tracking/workitems/execution/{{YYYY-MM-DD}}/` with the work item ID, URL, type, title, applied fields, and parent relationship.
5. On failure, report the error and suggest corrections or a retry.

## Success Criteria

* Project context is resolved and access is verified before field collection.
* The work item type is selected before collecting type-specific fields.
* Required fields are validated before creation.
* Parent hierarchy is validated when a parent ID is provided.
* The work item is created with correct metadata and interaction template formatting matching `{{contentFormat}}`.
* A tracking artifact exists in `.copilot-tracking/workitems/execution/{{YYYY-MM-DD}}/`.

## Error Handling

* Project inaccessible: display the error and prompt for correction.
* Invalid parent hierarchy: warn the user and suggest valid parent options.
* Required field missing after prompting: re-prompt until a value is provided.
* Creation failure: display the error message and suggest corrections.
* Parent work item not found: inform the user and offer to proceed without linking.

---

Proceed with creating the Azure DevOps work item following the Required Steps.
