---
name: implement-phase
description: Run the TDD implementation loop for a phase in an isolated worktree, then open a PR to the implementation branch
argument-hint: <phase-issue-number>
allowed-tools: Bash, Read, Glob, Grep, Agent
model: sonnet
---

Implement a phase autonomously using a TDD loop in a git worktree. The sub-agent writes tests, implements features, and opens a PR to the implementation branch when all success criteria pass.

**Before starting**: Read `.claude/plan-workflow-config.yml` for project configuration (repo, owner) and test commands. Read `../SHARED/GLOSSARY.md` for branch, worktree, and status conventions.

## Arguments

- `$0` — Phase issue number

## Steps

### 1. Fetch context

```bash
gh issue view $0 --repo <repo> --json number,title,body
```

Extract PLAN-XXXXX-N, the phase title, the success criteria checklist, and the impl plan issue number from the body.

```bash
gh issue view <impl-plan-issue> --repo <repo> --json number,title,body,labels
```

From the impl plan, identify the **paths** of source files relevant to this phase — handlers, workers, repos, components, and any neighbours that will need to be edited or referenced. Do **not** read these files into your own context. The sub-agent will read them in its own window.

### 2. Derive branches

Parse the plan identifier and phase number from the phase issue title (fetched in step 1):

```bash
marvin parse title "<phase issue title>"
```

Read the `plan:` line (e.g. `2`) and `phase:` line (e.g. `3`) from the output.

Resolve `<type>`: check the impl plan issue's labels (fetched in step 1) for `bug` or `enhancement` — per `../SHARED/LABELS.md`, the impl plan issue carries forward the source issue's type label. If `bug` is present, `<type>` is `bug`; otherwise (including when neither label is present) `<type>` is `feature`.

Then derive branch names using the source-issue number and the resolved type:

```bash
marvin names derive <plan> --type <type> --phase <phase>
```

If `marvin` exits with code 2, surface to the user: "Configuration missing — run `/configure-plan-plugin` first."

Read the `main_branch:`, `phase_branch:`, and `worktree_path:` lines from the output. Verify the trunk branch exists on the remote:

```bash
git ls-remote --heads origin <main_branch>
```

If not found, stop: "Trunk branch `<main_branch>` not found. Run `/start-impl <impl-plan-issue>` first."

### 2b. Pre-create the phase branch and worktree

Create the phase branch from the impl branch and add a worktree for it. This gives the sub-agent a correctly-based working directory without relying on the Agent tool to set up the branch.

If the worktree path already exists from a prior run, show the user `git -C <worktree_path> status --porcelain` and ask before removing it: removal is forced and discards uncommitted work. Only after they agree, run `marvin worktree remove <worktree_path>` and `marvin worktree prune`, then add it again.

```bash
marvin worktree add <worktree_path> <phase_branch> <main_branch>
```

`marvin worktree add` handles all three branch-state cases automatically:
- **Neither local nor remote exists**: creates the branch from `<main_branch>` and pushes it.
- **Remote exists, local does not**: fetches and tracks the remote branch.
- **Local branch already exists**: exits 1 with a clear message — a previous run left it behind. Stop and ask the user how to proceed — options are (a) reuse the existing branch by running `git worktree add <worktree_path> <phase_branch>` directly (`marvin worktree add` refuses when a local branch exists without a matching worktree mapping), or (b) delete the branch (`git branch -D <phase_branch>`) and then re-run `marvin worktree add`.

If `marvin` exits with code 2, surface to the user: "Configuration missing — run `/configure-plan-plugin` first."

`worktree_path` as derived in step 2 is relative to the repo root, not absolute. Resolve it to an absolute path before passing it to the sub-agent in step 4:

```bash
marvin worktree resolve <worktree_path>
```

Run this from the main repo root — `marvin worktree resolve` rejects a target that is not the calling process's own CWD or a descendant of it, so invoking it from inside a different linked worktree will fail. See `../SHARED/GLOSSARY.md` for the execution-scope rule. Use this resolved absolute path as `<absolute_worktree_path>` in step 4.

### 3. Move phase to In Progress

```bash
marvin board move $0 in-progress
```

If `marvin` exits with code 2, surface to the user: "Configuration missing — run `/configure-plan-plugin` first."

### 4. Spawn implementation sub-agent

Read `SUPPLEMENTS/LOOP.md` for the TDD loop instructions.

Spawn the `plan-workflow:tdd-implementer` agent (sonnet at `high` effort — set in `agents/tdd-implementer.md`) **without** `isolation: "worktree"` (the worktree was created in step 2b). Assemble the task prompt by **referencing** the inputs the sub-agent should fetch — do not paste full file contents into the prompt:

1. Phase issue number `$0` (and `gh issue view` command for it). The sub-agent fetches the title, objective, scope, TDD entry point, and success criteria itself.
2. Impl plan issue number (and `gh issue view` command for it). The sub-agent fetches the full component specs and design notes itself.
3. **Paths only** for the relevant source files identified in step 1 — the sub-agent reads them inside the worktree.
4. Branch names: phase branch `<type>/PLAN-XXXXX/phase-N`, trunk branch `<type>/PLAN-XXXXX/main`.
5. Absolute worktree path: `<absolute_worktree_path>` (resolved in step 2b via `marvin worktree resolve`).
6. Repo: `<repo>`.
7. Test commands from `.claude/plan-workflow-config.yml`.
8. Full instructions from `SUPPLEMENTS/LOOP.md` (paste this verbatim — it is the agent's primary procedural guide — except that `<absolute-path-to>` becomes the plugin's absolute path, since the sub-agent cannot resolve plugin-relative paths).

The sub-agent must not pause for user confirmation except on unresolvable failure or ambiguity.

### 5. Report results

When the sub-agent returns, report:
- PR URL (if created successfully)
- Test results summary
- Success criteria completed
- Any failures or escalations requiring input

If the sub-agent stopped on failure, present the diagnostic and ask how to proceed. If its report says progress has stalled on multiple criteria, offer to re-spawn `plan-workflow:tdd-implementer` with `model: "opus"` (the Agent call's `model` overrides the agent definition) and the same prompt plus the stalled run's report. The worktree keeps every criterion already committed, so the new run continues from the first criterion without a commit.

The worktree at `<worktree_path>` is **left in place** until `/wrap-phase` runs after merge — reviewers may want to test the branch locally, and the user may push correction commits from it.

**During implementation or before opening the PR** (optional):
- Run `/plan-drift <phase-issue-number>` to audit the worktree's diff against the phase spec — checks per-criterion coverage and flags out-of-scope or interface-divergent changes early.

**After the PR is opened**:
- Run `/plan-drift <phase-issue-number>` again if the PR has additional commits beyond the worktree audit, then `/review-phase <phase-issue-number>` for an opus code review. Address blocking findings before merging.

**After the PR is merged**:
- Run `/wrap-phase <phase-issue-number> <impl-plan-issue-number>` to capture decisions, close the phase issue, move it to Done, and clean up the worktree.
- If more phases remain: `/implement-phase <next-phase-issue-number>`
- If this was the last phase: `/review-impl <impl-plan-issue-number>` for a comprehensive cross-phase review, then `/finish-impl <impl-plan-issue-number>`.
