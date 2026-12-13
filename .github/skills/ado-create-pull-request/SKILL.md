---
name: ado-create-pull-request
description: Generate pull request description, discover related work items, identify reviewers, and create Azure DevOps pull request with all linkages. Use when asked to run ado create pull request or invoke /ado-create-pull-request.
license: MIT
metadata:
  source: microsoft/hve-core
  source-version: 3.2.2
  original-prompt: .github\prompts\ado\ado-create-pull-request.prompt.md
---

# Create Azure DevOps Pull Request with Work Item & Reviewer Discovery

## Skill setup

Apply the [Copilot CLI compatibility guidance](..\..\skill-resources\hve-core-prompts-3.2.2\runtime.md) before following this workflow. Work in the active repository.
Read the bundled [ADO Backlog Manager profile](..\..\skill-resources\hve-core-prompts-3.2.2\.github\agents\ado\ado-backlog-manager.agent.md); its role-specific phases and requirements are part of this skill.

Invoke as `/ado-create-pull-request` with natural-language context or named arguments.

Bind the workflow's `{{name}}` placeholders using these defaults:

| Input | Default when omitted |
| --- | --- |
| `adoProject` | `hve-core` |
| `repository` | Follow the workflow's input rules. |
| `baseBranch` | `origin/main` |
| `sourceBranch` | Follow the workflow's input rules. |
| `isDraft` | `false` |
| `includeMarkdown` | `true` |
| `workItemIds` | Follow the workflow's input rules. |
| `similarityThreshold` | `0.2` |
| `areaPath` | Follow the workflow's input rules. |
| `iterationPath` | Follow the workflow's input rules. |
| `workItemStates` | `New,Active,Resolved` |
| `noGates` | `false` |

Original prompt: [ado\ado-create-pull-request.prompt.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\prompts\ado\ado-create-pull-request.prompt.md).

Follow all instructions from [ado-create-pull-request.instructions.md](..\..\skill-resources\hve-core-prompts-3.2.2\.github\instructions\ado\ado-create-pull-request.instructions.md)

## Inputs

* {{adoProject}}: Azure DevOps project identifier.
* {{repository}}: (Optional) Repository name or ID for the pull request. Discover with ado tools if needed.
* {{baseBranch}}: Git comparison base and target branch for the PR.
* {{sourceBranch}}: Source branch for the pull request (defaults to current branch).
* {{isDraft}}: Whether to create the PR as a draft.
* {{includeMarkdown}}: Include markdown file diffs in pr-reference.xml (passed as --no-md-diff if false to the pr-reference skill).
* {{workItemIds}}: (Optional) Comma-separated work item IDs to link (skips work item discovery if provided).
* {{similarityThreshold}}: Minimum similarity score for work item relevance (0.0-1.0).
* {{areaPath}}: (Optional) Area Path filter for work item searches.
* {{iterationPath}}: (Optional) Iteration Path filter for work item searches.
* {{workItemStates}}: (Optional) Comma-separated states to include in work item searches.
* {{noGates}}: Skip all confirmation gates and create PR immediately with discovered work items and minimum 2 optional reviewers.

## Instructions

Proceed through the PR creation workflow following all Azure DevOps Pull Request Creation & Workflow instructions.
