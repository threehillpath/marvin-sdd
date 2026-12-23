---
name: review-impl
description: Comprehensive code-review of the impl PR (trunk branch → main) after it is opened by finish-impl
argument-hint: <impl-plan-issue-number>
allowed-tools: Bash, Read, Agent
model: sonnet
---

Run after `/finish-impl` has opened the impl PR to main. Spawns the `code-reviewer` sub-agent (opus at `xhigh` effort, fresh context) that reviews the cumulative impl-branch diff against `main`, treating the impl plan as the spec and the accumulated wrap-phase comments as the record of intentional drift. Posts findings as a GitHub PR review. Catches integration issues that no individual phase review could see.

**Before starting**: Read `.claude/plan-workflow-config.yml` for project configuration. Read `../SHARED/GLOSSARY.md` for naming and status conventions.

## Arguments

- `$0` — Impl plan issue number (the parent `[PLAN-XXXXX]` issue)

## Steps

### 1. Locate the open impl PR and verify all phases are merged

```bash
gh issue view $0 --repo <repo> --json number,title,body,comments
```

Extract PLAN-XXXXX from the title using:

```bash
marvin parse title "<issue title>"
```

Read the `plan_number:` line from the output (e.g. `plan-00042`) and use it as `<plan>` in subsequent steps.

Verify all phases for this plan are merged:

```bash
marvin issue tree $0
```

This returns one pipe-delimited line per node — `<kind> | #<number> | <state> | <status> | <title>` — with `kind` one of `arch`, `impl`, `phase`, `task`. Filter for lines where `kind` is `phase`. If zero `phase` lines are found (not the same as an empty result — `issue tree` always emits the target's own node), this plan predates sub-issue linking; fall back to:

```bash
marvin issue list --label "plan:phase" --title-prefix "[PLAN-XXXXX-" --state all
```

Note the trailing hyphen and **no closing bracket** — this is a true string-prefix match against phase titles like `[PLAN-XXXXX-1] ...`, unlike the closing-bracket form. This returns one pipe-delimited line per issue — `<number> | <state> | <labels-comma-joined> | <title>`.

For a multi-impl track (`[PLAN-XXXXX-A]`, `[PLAN-XXXXX-B]` — see `../SHARED/GLOSSARY.md`), apply the same rule one level deeper and use `--title-prefix "[PLAN-XXXXX-<suffix>-"` (e.g. `"[PLAN-00042-A-"`), so the fallback does not also match the sibling track's phases.

If any phase has `state != CLOSED`, list the still-open phases and ask the user whether to proceed anyway. If `marvin` exits with code 2, surface to the user: "Configuration missing — run `/configure-plan-plugin` first."

Locate the open impl PR:

```bash
marvin pr find "[PLAN-XXXXX]" --state open
```

The output includes `found:`, `number:`, `url:`, `head:`, `base:`, and `state:` lines. If `found` is `false`, stop: "No open impl PR found — run `/finish-impl $0` first." If `marvin` exits with code 2, surface to the user: "Configuration missing — run `/configure-plan-plugin` first." Capture the PR number and read the trunk branch directly from the `head:` line (call it `<main_branch>`) — no need to reconstruct it, since the PR already exists and carries its real branch name; the base is `main` (also available as the `base:` line).

Confirm the local impl branch is current:

```bash
git fetch origin <main_branch>
```

### 2. Spawn the review sub-agent

Spawn an **Agent** with:

- `subagent_type: "plan-workflow:code-reviewer"` (opus at `xhigh` effort, read-only tools — set in `agents/code-reviewer.md`)
- No worktree isolation (review is read-only)

Prompt template:

> You are reviewing an implementation PR before it merges to main. Your output is a single JSON object per the format in `<absolute-path-to>/skills/SHARED/REVIEW_FINDING_FORMAT.md`. Read that file first, then read `<absolute-path-to>/skills/SHARED/REVIEW_RUBRIC.md` for the rubric. The `integration` category is in scope for this review.
>
> **PR to review**: #<pr-number> in repo `<repo>`. Head: `<main_branch>`. Base: `main`.
> **Impl plan (the spec)**: #$0 in repo `<repo>`. Read the body for component sections, success criteria, and TDD entry points.
> **Phase wrap-up comments**: comments on issue #$0 posted by `/wrap-phase`. These record decisions, scope changes, deferred items, and corrections. Drift recorded here is **not** a finding — it is the legitimate channel.
>
> Fetch the inputs you need with these commands (run them yourself):
>
> ```
> gh issue view $0 --repo <repo> --json title,body,comments
> gh pr view <pr-number> --repo <repo> --json title,body,commits,files
> gh pr diff <pr-number> --repo <repo>
> git fetch origin main <main_branch>
> git log origin/main..origin/<main_branch> --oneline
> ```
>
> Read the diff fully. Review by component sections from the impl plan, not by phase — the goal is to catch things that span phases. Pay particular attention to:
>
> - **Integration**: cross-phase consistency, deferred items not picked up, migration ordering, two phases adding similar helpers, schema columns added by one phase and not used by another.
> - **Spec drift not in wrap-up**: divergence from the impl plan that is not documented in any phase wrap-up comment.
> - **Self-review at the impl level**: missing exports/registrations that a phase missed because the registration site lives outside the phase's scope.
> - **Standard rubric categories**: tdd, correctness, security across the cumulative change.
>
> The cumulative diff is larger than a single phase's; trace data paths end-to-end across phases, verify barrel files contain exports added by every phase, walk migration steps in commit order to confirm they apply cleanly.
>
> Return **only** the JSON object specified in `REVIEW_FINDING_FORMAT.md`. No surrounding prose, no code fence.

### 3. Parse and validate the response

Same validation as `review-phase` step 4. The `integration` category is valid in this skill's output (it is not valid in `review-phase`).

### 4. Render the findings for review

Present a human-readable summary, grouped by category since cross-cutting findings benefit from grouping:

```
Review of implementation <main_branch> (vs main)

Verdict: <verdict>

<summary paragraph>

Blocking (<count>):
  Integration:
    [B1] <file>:<line> — <summary>
  TDD:
    [B2] <file>:<line> — <summary>
  ...

Nits (<count>):
  ...
```

Ask: **"Post this as a GitHub PR review on #<pr-number>? (yes / edit / cancel)"**

- `yes` — proceed to step 5.
- `edit` — show the full JSON; let the user remove or downgrade specific findings. Re-render after edits.
- `cancel` — stop. Do not post anything.

### 5. Post the review to GitHub

Post inline comments and a top-level review using the same pattern as `review-phase` step 6.

For each finding, post an inline comment via the API using the head SHA:

```bash
HEAD_SHA=$(gh pr view <pr-number> --repo <repo> --json headRefOid --jq '.headRefOid')

gh api -X POST repos/<repo>/pulls/<pr-number>/comments \
  -f commit_id="$HEAD_SHA" \
  -f path="<file>" \
  -F line=<line> \
  -f side="RIGHT" \
  -f body="$(cat <<'EOF'
**[<id>] <category> — <severity>**

<summary>

<details>

**Suggested fix**: <suggested_fix>

_Evidence_: <evidence>
EOF
)"
```

If a line is outside the diff, include that finding in the top-level review body under "Findings without anchorable line" instead. Do not stop for one bad anchor.

Submit the top-level review. Set the event flag from the verdict: `--approve`, `--request-changes`, or `--comment`. GitHub rejects the first two on a PR you authored; when it does, resubmit with `--comment`. The `**Verdict**` line in the body keeps the verdict visible either way. Append any "Findings without anchorable line" section to the same body.

```bash
gh pr review <pr-number> --repo <repo> <event-flag> --body "$(cat <<'EOF'
**Verdict**: <verdict>

<summary paragraph>

Findings recorded inline. See <count> blocking and <count> nit comments below.
EOF
)"
```

### 6. Cache the findings JSON

Cache the validated findings JSON so a future auto-fix loop can read it without re-running the review:

```bash
echo "<findings JSON>" | marvin findings cache <plan> reviews impl-XXXXX
```

Where `<plan>` is the plan identifier from step 1 (e.g. `plan-00042`) and `impl-XXXXX` matches the plan number (e.g. `impl-00042`). The cache is stored under `.claude/cache/<plan>/reviews/impl-XXXXX.json` and is gitignored by convention.

### 7. Confirm and direct next step

Report:
- Review URL (link to the GitHub review)
- Verdict
- Blocking count, nit count
- Cached findings path (`.claude/cache/<plan>/reviews/impl-XXXXX.json`)

Direct the user:

- If `verdict` is `request-changes`: "Address findings on the impl branch (either as new commits to `<main_branch>` directly, or by opening a follow-up phase if the work is large), then re-run `/review-impl $0` for a fresh pass."
- If `verdict` is `approve` or `comment`: "Ready to merge when you are. After merge, the impl plan issue will auto-close via `Closes #$0` in the PR body — move it to Done on the board manually if needed."
