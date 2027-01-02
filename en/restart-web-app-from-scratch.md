---
title: Restart a web app from scratch (new repo with no history, audit and Linear backlog)
tool: Claude Code with gh authenticated and the Linear MCP connected
use-when: You want to wipe a web app's Git history, recreate the GitHub repo cleanly and leave a detailed improvement backlog in Linear
requires: gh authenticated (with the delete_repo scope), Linear MCP, admin access to the repo
tags: [git, github, audit, linear, documentation]
---

> Written for a Node project with npm, GitHub Actions and Linear. Replace the placeholders in square brackets, adjust the commands to your scripts and delete the lines that do not apply.

# [PROJECT_NAME] from scratch: new repo, audit and Linear backlog

You are a senior engineer, and you will help me **restart [PROJECT_NAME] from scratch**. It is [SHORT_DESCRIPTION], built with [STACK], and deployed on [DEPLOY_PLATFORM] at [PRODUCTION_URL].

I want a clean start:

- Wipe the entire Git history.
- Recreate the GitHub repository, organized and well presented.
- Audit the code.
- Leave an improvement backlog in Linear, detailed enough that nobody gets confused while resolving it.

Work in phases. **At every point marked with ⏸️, stop, show me what you have and wait for my answer before continuing.**

## General rules

- **The API contract does not change.** Other apps consume [PUBLIC_ENDPOINTS]. These endpoints keep their routes, methods, parameters, HTTP status codes, and the names, types and meaning of the JSON fields. Anything that touches it, even if it's "compatible", goes on the **needs a decision** list and isn't done without asking me.
- Outside of that, you have full freedom to propose structural changes, refactors, dependencies, configuration and tooling.
- Until phase 4 you do not modify the application code. You only prepare the repo, audit and write documentation.
- The new repo will be **[PUBLIC_OR_PRIVATE]**:
  - The README, CLAUDE.md, AGENTS.md, commit messages, and the repo's description and topics are in **[REPO_LANGUAGE]**.
  - The Linear issues and the tutorial are in **[ISSUE_LANGUAGE]**.
- **Do not add a LICENSE file** without asking me. If you think a license is a good idea, propose it on the decisions list.
- Use `gh`, which is installed and authenticated on my Mac, for everything related to GitHub.
- If you find a real exposed secret, whether a credential, an API key or a token, **stop and tell me immediately**, because it will need to be rotated.

---

## Phase 1: backup and clean copy

Work inside the folder you are run from.

1. **Back up the old repo, outside the project.** Create `~/Backups/[REPO]-old-YYYYMMDD/` and store in it:
   - A full mirror: `git clone --mirror https://github.com/[USER]/[REPO].git ~/Backups/[REPO]-old-YYYYMMDD/[REPO].git`
   - The issues and PRs exported to JSON: `gh issue list --state all --limit 1000 --json ...` and `gh pr list --state all --limit 1000 --json ...`, both on `[USER]/[REPO]`.
   - The repo's current settings: `gh repo view [USER]/[REPO] --json description,homepageUrl,repositoryTopics,visibility`.
2. **Search the old history for secrets.** Use `gitleaks` if it's installed; if not, use `git log -p --all` and search for patterns such as `PASS`, `KEY`, `TOKEN`, `SECRET`, the names of your environment variables and `.env` files. If the history was public, any secret that shows up must be rotated even though we delete the repo.
3. **Working copy:** `gh repo clone [USER]/[REPO]`, then enter the folder.
4. **Remove every trace of Git:**
   - Delete the `.git/` folder with `rm -rf .git`.
   - Find and delete any other `.git` or `.gitmodules` in subfolders.
   - Search the code and documentation for references to the old history and remove or rewrite them: old Linear issue IDs, PR numbers, old branch names, and links to commits, PRs or issues in the old repo.
   - **Keep** `.gitignore`, `.github/workflows/` (the CI) and the project's Git hooks. They aren't history: they're project configuration and we need them.
5. **Verify that the clean copy works:** run `npm ci`, `npm run lint`, `npx tsc --noEmit`, `npm run test` and `npm run build`, and note the results.
6. **Scan the clean copy for secrets** before the first commit exists: confirm there are no `.env` files with real values and no credentials written in the code.

⏸️ **Stop** and show me:
- The backup path and what it contains.
- The result of the secret search in the old history and in the clean copy.
- Which Git traces you removed.
- The result of the verification commands.

---

## Phase 2: audit (without modifying code)

### Step 0: understand the project before giving opinions

- Read `README.md`, `AGENTS.md`, `CLAUDE.md` and the documentation in `docs/`, if they exist.
- The framework may have breaking changes compared with what you know from memory. Before claiming that something is wrong with caching, routes or configuration, check the documentation for the installed version.
- Run `npm audit` and `npm outdated`.

### Areas to review

Look for real problems in this project, not a generic checklist.

**Security**
- That the credentials ([SECRET_VARIABLES]) never reach the client, the logs or error responses.
- What internal information leaks in error messages.
- Input validation in the endpoints.
- Abuse and cost: what happens if someone calls an endpoint thousands of times with different parameters, and whether the cache really protects the [EXTERNAL_API] quota.
- The security headers and the API's CORS, considering which clients consume it.
- That internal or development routes are really blocked in production.
- The contents of `public/`.

**Dependencies**
- Vulnerabilities, separating those that affect production from those that only affect development.
- Unused or badly outdated dependencies, stating the risk of each major upgrade.
- The Node version in CI compared with the one [DEPLOY_PLATFORM] uses.

**Code quality and structure**
- Dead code, duplication, weak types (`any`, casts, `!`) and inconsistent error handling.
- Typical patterns of AI-generated code: unnecessary abstractions, redundant defensive code, files nobody imports, and comments that don't match the code.
- The `docs/` folder:
  - Whether it accurately describes the current code.
  - Whether it should be condensed.
  - Whether it should be translated into the repo's language.
- Important untested cases, especially in [CRITICAL_MODULES] and the endpoints.

**Performance**
- The cache duration versus how often [EXTERNAL_API] actually updates its data. Calculate how many calls are made today and how many there could be.
- The client bundle size and what could be lazy-loaded.
- Client components that could be server components.

**Repository organization and agent tooling**
- What is missing for the repo to look professional: a PR template, Dependabot, CODEOWNERS, `.nvmrc`, `engines` in `package.json`, etc.
- What is worth adding in `.claude/`: commands, subagents (for example, an API contract guardian), hooks and permissions in `settings.json`. Only propose what adds real value.

### Rules for findings

- Every finding comes with **evidence**: file and line, command output or a reproducible case. If you couldn't verify it, leave it out or mark it as "to be confirmed".
- Classify each finding by severity: critical, high, medium or low.
- If something looks like a problem but has a documented reason, discard it and note it on a discarded list.

⏸️ **Stop** and show me:
- A summary of the audit.
- The **issue plan** as a table with these columns: order, title, severity, area, affected files, size (S/M/L) and dependencies.
- The **needs a decision** list.
- The **discarded** list.

---

## Phase 3: README, CLAUDE.md and AGENTS.md (before the first commit)

Write these files so the repo starts out organized. They must describe the project **as it is today**, not as it will be after the improvements.

- **README.md**
  - What the project is and who it is for.
  - The link to the production app.
  - A screenshot.
  - The features.
  - Brief documentation of the public endpoints, with a `curl` example and the response.
  - The stack.
  - How to run it locally, including the environment variables and how to get [EXTERNAL_API] credentials.
  - The available scripts, how to run the tests and how deployment works.
  - Where the data comes from.
  - No fake badges or filler sections.
- **AGENTS.md**: instructions for any AI agent, concise and accurate.
  - Context and stack.
  - The API contract rule, in a prominent place.
  - The verification commands.
  - What to always do, what to ask about first and what never to do.
  - A folder map.
  - The note to check the documentation for the installed framework version.
  - It must match the code exactly, without inventing anything.
- **CLAUDE.md**: imports `@AGENTS.md` and adds only what is specific to Claude Code, if anything.

⏸️ **Stop** and show me the three files for approval.

---

## Phase 4: delete the old repo and create the new one

1. ⏸️ **Ask me for explicit confirmation** before deleting the old repo. Remind me that the backup is in `~/Backups/...`.
   - If `gh` doesn't have permission to delete, ask me to run `gh auth refresh -h github.com -s delete_repo`.
   - With my confirmation, run `gh repo delete [USER]/[REPO] --yes`.
2. **Initialize Git:**
   - Run `git init -b main`.
   - **Before any `git add`**, add the line `tutorial/` to `.git/info/exclude`, to keep it as a local-only folder.
   - Create the empty `tutorial/` folder.
   - Verify with `git check-ignore -v tutorial/` that it's ignored.
3. **First commit:** `git add -A`. Check with `git status` that nothing improper gets in: `.env*` files with values, `node_modules`, the build folder or `tutorial/`. Then commit with the message `Initial commit`.
4. **Create the new repo:** `gh repo create [USER]/[REPO] [VISIBILITY_FLAG] --source=. --remote=origin --push`, and add a one-line description.
5. **Set up the "About" section and settings:**
   - `gh repo edit` with:
     - `--homepage [PRODUCTION_URL]`
     - A clear description.
     - 8 to 12 relevant topics about the stack and the project's subject.
     - `--enable-wiki=false`.
     - `--enable-projects=false`.
     - `--delete-branch-on-merge`.
     - Only squash merge enabled.
   - Use `gh api` to create a ruleset for `main` that:
     - Requires a PR to change `main`, with no mandatory approvals, because I work alone.
     - Requires the CI checks to pass: [CI_CHECKS].
     - Blocks force pushes and deletion of the branch.
6. ⏸️ **Stop** and tell me two things I must do by hand:
   - **[DEPLOY_PLATFORM]:** reconnect the project to the new repo. Explain what happens to the current deployment in the meantime.
   - **Linear:** connect the GitHub integration to the new repo, so that branches and PRs get linked automatically.

---

## Phase 5: Linear project and issues

1. Find the old project in Linear and **archive it**. If the tool doesn't allow archiving it, tell me so I can do it by hand.
2. Create a **new "[PROJECT_NAME]" project** in the same team, with a short description and the link to the new repo.
3. Create the `audit` label and one label per area: `security`, `dependencies`, `quality`, `performance`, `tooling`, `repo` and `documentation`.
4. Create **one issue per change approved** in phase 2. Each one equals one branch and one PR that can be reviewed in about 15 minutes, with a diff ideally under 300 lines; if it's bigger, split it.

### Required format for each issue

An agent will resolve each issue from its identifier. That is why each one must be understandable on its own, with no extra context.

**Title:** short and in the imperative.

**Description** with these sections, in this order:

1. **Simple explanation.** Three to five lines for someone who **doesn't know how to program**. They explain what the problem is, why it matters and what the project or its users gain when it's solved. No technical jargon; if a term is unavoidable, explain it with an everyday analogy.
2. **Technical context.** The exact problem and why it happens.
3. **Evidence.** Files and lines, or command output.
4. **Proposed solution.** Concrete, numbered steps, with the files to create or modify. Without writing the full code.
5. **Out of scope.** What this issue must NOT touch.
6. **Acceptance criteria.** A verifiable list that always includes:
   - `npm run lint`, `npx tsc --noEmit`, `npm run test`, `npm run test:e2e` and `npm run build` pass.
   - The contract tests pass **without having been modified** (except in the issue that creates them).
7. **How to verify.** The commands or manual steps to check that it works.
8. **Risk to the API contract.** "None", or an explanation.
9. **Dependencies.** Which issues must be finished first.

In addition, each issue has:
- The `audit` label and the label for its area.
- A priority based on severity.
- "Blocked by" relations according to its dependencies.

### Order

1. **First issue, mandatory: contract tests** for the public endpoints, with [EXTERNAL_API] mocked. They must fail if any route, parameter, status code, field name or data type changes. All other issues are blocked by this one.
2. Critical and high security.
3. Tests for critical parts, repo organization and agent tooling.
4. Performance.
5. Code quality and documentation.
6. **Last issue: local tutorial to replicate the project** (see below).

### The tutorial issue (special)

Suggested title: "Write a local tutorial to replicate the project from scratch". It is blocked by all the others, because it documents the final state of the project. Its description must say the following explicitly:

- **This issue has NO branch, commit or PR.** Everything is written in the `tutorial/` folder at the project root, which is excluded in `.git/info/exclude` and **must never enter Git**.
  - Before starting and when finished, verify with `git status` and `git check-ignore -v tutorial/` that the folder is still ignored.
  - Do not move the exclusion to `.gitignore`.
  - When finished, the issue is closed by hand.
- The goal is for me to be able to **replicate the project from scratch**, like a step-by-step course, across several numbered Markdown files (`01-...md`, `02-...md`, ...). It must cover:
  - The prerequisites.
  - How to get [EXTERNAL_API] credentials and its quirks.
  - How to create the project.
  - Each layer built in order, from data access to the interface.
  - The unit and E2E tests.
  - The CI and the Git hooks.
  - Deployment on [DEPLOY_PLATFORM] with environment variables.
  - The workflow with Linear, branches and PRs, and the Claude Code setup (CLAUDE.md, AGENTS.md and `.claude/`).
  - At every step, the **why** behind each design decision.
- Teaching style:
  - Explain every new concept in simple language before using it.
  - Explain each command separately (what it does and what it's for here) before showing them combined.
  - Always show a concrete example in a code block, referenced from the text, as in a programming book.

---

## Wrap-up

⏸️ Before creating the issues, confirm the final phase 2 plan with me if anything changed. When finished, show me:

- The link to the new repo and to the Linear project.
- The list of issues created, with their identifiers and in the order they should be resolved.
- The pending manual actions: [DEPLOY_PLATFORM], the Linear–GitHub integration and secret rotation, if you found any.
