# antigravity-workflows

**antigravity-workflows** is an Antigravity CLI plugin that uses separate agents to implement and review code changes. The main agent decides which issues need a fix and which suggestions would just add unnecessary code.

Say you want to export the current page of search results as CSV.

- A reviewer flags that the file contains only 50 of 12,000 matches. The main agent can decline the suggestion to export everything.
- On page two, the export still returns page one. The agent sends that bug back for a fix. Reviewers recheck the fix and anything it affects without reopening the decision to export one page.

For larger changes, a separate reviewer checks the design itself against your original request. If the design included a backend export service from the start, the reviewer can question whether saving the visible rows requires that service at all.

Use the workflow when you want independent review without turning every suggestion into code you'll have to maintain. The extra calls cost time and tokens. If you prefer to work directly in Antigravity, you can [install just the eight guidance skills](#guidance-only).

## Quick start

Choose the full workflow or guidance only. Both install as `antigravity-workflows`, so running either install command replaces the current plugin, including any local edits.

### Full workflow

Install the guidance skills, recipes, and custom agents. Start the main agent, `workflows`, in your project directory.

```sh
agy plugin install https://github.com/shinpr/antigravity-workflows
agy --agent workflows
```

Start with `recipe-implement` and your request.

```text
/antigravity-workflows:recipe-implement Export the current page of search results as CSV, preserving the visible sort order.
```

The main agent estimates the work and selects a workflow based on the code and your request. **For a small change with a clear implementation path, confirming the scope starts implementation.** For larger changes, you review the design and work plan before giving the go-ahead.

After approval, agents verify each task and **commit the changes automatically** once repository checks pass. Separate agents review the completed change for code quality and security. Fixes within scope proceed without further approval.

### Guidance only

Keep your own development process. Install the [eight skills](guidance/skills) that help you scope changes, choose tests, and evaluate review feedback, without the recipes or custom agents:

```sh
agy plugin install https://github.com/shinpr/antigravity-workflows/tree/main/guidance
```

Start `agy` as usual. Antigravity loads relevant skills as you work. For example, if a reviewer suggests exporting all 12,000 rows, you can ask whether that suggestion fits the original request. The `reviewee-judgment` skill helps you assess the comment without starting another review.

## Recipes

Recipes are available only with the full workflow. `recipe-implement` chooses the backend, frontend, or fullstack workflow. Use the other recipes to resume at a specific stage or run a standalone task. If you request a review on its own, the agent asks before applying fixes.

<details>
<summary>All 18 recipes</summary>

### General and backend

| Recipe | When to use it |
|---|---|
| `/antigravity-workflows:recipe-implement` | Take a change from requirements through implementation and independent review. |
| `/antigravity-workflows:recipe-design` | Agree on requirements and design the change before committing to implementation. |
| `/antigravity-workflows:recipe-plan` | Turn an approved design into a work plan and create skeletons for the integration or end-to-end tests it needs. |
| `/antigravity-workflows:recipe-prepare-implementation` | Prepare local tools an approved work plan requires. |
| `/antigravity-workflows:recipe-build` | Start or resume backend implementation from a work plan. |
| `/antigravity-workflows:recipe-review` | Check design compliance, code quality, and security. |
| `/antigravity-workflows:recipe-quality-profile` | Define repository-specific quality rules in `docs/project-context/quality.yaml`. |
| `/antigravity-workflows:recipe-diagnose` | Investigate a failure and get a proposed fix without changing code. |
| `/antigravity-workflows:recipe-reverse-engineer` | Document product requirements and design from an existing codebase. |
| `/antigravity-workflows:recipe-add-integration-tests` | Add integration or end-to-end tests for behavior specified in a design document. |
| `/antigravity-workflows:recipe-update-doc` | Revise an existing requirements document, design document, or architecture decision record and review the changes. |

### Frontend (React and TypeScript)

| Recipe | When to use it |
|---|---|
| `/antigravity-workflows:recipe-front-design` | Define the UI and design a frontend change. |
| `/antigravity-workflows:recipe-front-adjust` | Adjust an existing UI using the code, screenshots, or other references. |
| `/antigravity-workflows:recipe-front-plan` | Plan frontend work and test coverage from an approved design. |
| `/antigravity-workflows:recipe-front-build` | Start or resume frontend implementation from a work plan. |
| `/antigravity-workflows:recipe-front-review` | Review a frontend change against its design. |

### Fullstack

| Recipe | When to use it |
|---|---|
| `/antigravity-workflows:recipe-fullstack-implement` | Start a cross-layer change with separate backend and frontend designs. |
| `/antigravity-workflows:recipe-fullstack-build` | Implement a work plan that spans both layers. |

</details>

## Project files

Work plans and task files are temporary. Unless your team reviews them in Git, add `docs/plans/` to your project's `.gitignore`. Keep requirements, architecture decisions, UI specifications, and design documents under version control.

## License

[MIT](LICENSE)
