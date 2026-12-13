---
title: HVE Artifacts
description: A catalog of GitHub Copilot customizations for Hyper-Velocity Engineering
---

## HVE Artifacts

This collection helps teams reuse **Hyper-Velocity Engineering (HVE)** workflows
in GitHub Copilot. When you need to plan a feature, review a change, or triage a
backlog, start with an existing artifact rather than writing a new prompt from scratch.

### Explore the collection

| Browse                       | Use it to                                             | Example                   |
|------------------------------|-------------------------------------------------------|---------------------------|
| [Agents][agents]             | Give Copilot a role for a multi-step task.            | [Functional code review]  |
| [Prompts][prompts]           | Start a recurring task with a specific request.       | [Sprint planning]         |
| [Instructions][instructions] | Apply the same rules across tasks or files.           | [Commit messages]         |
| [Skills][skills]             | Follow a procedure with its scripts and references.   | [Pull request references] |

> [!TIP]
> To see how a prompt and an agent work together, open the [task planning prompt].
> It selects the [Task Planner agent] and tells it where to find the research for
> an implementation plan.

[agents]: .github/agents/
[prompts]: .github/prompts/
[instructions]: .github/instructions/
[skills]: .github/skills/
[Functional code review]: .github/agents/code-review/functional-code-review.agent.md
[Sprint planning]: .github/prompts/ado/ado-sprint-plan.prompt.md
[Commit messages]: .github/instructions/hve-core/commit-message.instructions.md
[Pull request references]: .github/skills/shared/pr-reference/SKILL.md
[task planning prompt]: .github/prompts/hve-core/task-plan.prompt.md
[Task Planner agent]: .github/agents/hve-core/task-planner.agent.md
