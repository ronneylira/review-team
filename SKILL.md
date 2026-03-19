---
name: review-team
description: "Run a multi-perspective adversarial code review. Uses 3 isolated agents (Reviewer, Critic, Lead) to find issues and verify them with high fidelity. Invoke with /review-team <PR#>, /review-team -b <branch>, or /review-team [path]."
argument-hint: "[PR# | -b <branch> [--base <base>] | path]"
disable-model-invocation: true
---

# Review Team — Adversarial Code Review

Run a 3-agent adversarial code review. Each agent runs in isolation via the Agent tool.

## Usage

```
/review-team 123                        # Review PR #123 changed files
/review-team -b feature-xyz             # Review files changed in feature-xyz vs main
/review-team -b feature-xyz --base dev  # Review files changed in feature-xyz vs dev
/review-team src/                       # Review specific directory
/review-team src/auth.ts                # Review specific file
/review-team                            # Review all staged + unstaged changes
```

## Target

The raw arguments are: $ARGUMENTS

**Parse the arguments as follows:**

1. If arguments match a number (e.g. `123`): this is a **PR mode**.
   - Run `gh pr diff $NUMBER --name-only` using the Bash tool to get the list of changed files.
   - Also run `gh pr view $NUMBER --json title,body,comments,reviews` to capture PR context (title, description, existing comments, review threads).
   - If the command fails, report the error and stop.
   - If no files changed, tell the user and stop.
   - The scan target is the list of changed files (scan full contents, not just the diff).
   - Pass the PR context to the Reviewer so it can check against PR description claims.

2. If arguments contain `-b <branch>`: this is a **branch diff mode**.
   - Extract the branch name after `-b`.
   - If `--base <base-branch>` is also present, use that as the base. Otherwise default to `main`.
   - Run `git diff --name-only <base>...<branch>` to get the list of changed files.
   - If the command fails, report the error and stop.
   - If no files changed, tell the user and stop.
   - The scan target is the list of changed files (scan full contents).

3. If arguments are a path (file or directory): this is **path mode**.
   - The scan target is the given path.

4. If no arguments: this is **working changes mode**.
   - Run `git diff --name-only` and `git diff --name-only --staged` to get all modified files.
   - If no files changed, tell the user and stop.
   - The scan target is the list of changed files (scan full contents).

## Execution Steps

You MUST follow these steps in exact order. Each agent runs as a separate subagent via the Agent tool to ensure context isolation.

### Step 1: Parse arguments and resolve target

Follow the rules in the **Target** section above. Collect the file list and any PR context.

### Step 2: Read the prompt files

Read these files using the skill directory variable:
- ${CLAUDE_SKILL_DIR}/prompts/reviewer.md
- ${CLAUDE_SKILL_DIR}/prompts/critic.md
- ${CLAUDE_SKILL_DIR}/prompts/lead.md

### Step 3: Run the Reviewer Agent

Launch a general-purpose subagent with the reviewer prompt. Include:
- The scan target (file list or path)
- If PR mode: the PR context (title, body, existing comments)
- If branch/working mode: the base branch for context

The Reviewer must use tools (Read, Glob, Grep, Bash for `git diff`) to examine the actual code. Use `model: "sonnet"` for this agent.

Wait for the Reviewer to complete and capture its full output.

### Step 3b: Check for findings

If the Reviewer reported TOTAL FINDINGS: 0, skip Steps 4-5 and go directly to Step 6 with a clean report.

### Step 4: Run the Critic Agent

Launch a NEW general-purpose subagent with the critic prompt. Inject the Reviewer's structured finding list (REV-IDs, files, lines, claims, evidence, severity, points). Do NOT include narrative or methodology text.

The Critic must independently read the code to challenge each finding. Use `model: "sonnet"` for this agent.

Wait for the Critic to complete and capture its full output.

### Step 5: Run the Lead Agent

Launch a NEW general-purpose subagent with the lead prompt. Inject BOTH:
- The Reviewer's full report
- The Critic's full challenge report

The Lead must independently read the code to make final judgments. Use `model: "sonnet"` for this agent.

Wait for the Lead to complete and capture its full output.

### Step 6: Present the Final Report

Display the Lead's final consolidated review to the user. Include:
1. Summary stats (total found, confirmed, dismissed)
2. Confirmed findings table sorted by severity
3. Low-confidence items flagged for manual review
4. A collapsed section with dismissed findings (for transparency)

If zero findings were confirmed, say so clearly — a clean review is a good result.
