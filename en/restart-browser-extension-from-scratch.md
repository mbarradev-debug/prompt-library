---
title: Restart a browser extension from scratch (new repo with no history, technical and UX audit, retention and Linear backlog)
tool: Claude Code with gh authenticated and the Linear MCP connected
use-when: You want to wipe the Git history of a published Chrome extension, recreate its GitHub repo cleanly and leave a detailed improvement backlog in Linear, without affecting the users who already have it installed
requires: gh authenticated, Linear MCP, admin access to the repo
tags: [git, github, audit, ux, retention, linear, documentation, chrome-extension]
---

> Written for a Chrome extension built with WXT, npm and Linear. Replace the placeholders in square brackets, adjust the commands to your scripts and delete the lines that do not apply.

# [EXTENSION_NAME] extension from scratch: new repo, audit and Linear backlog

You are a senior engineer, and you will help me **restart the repository of the "[EXTENSION_NAME]" Chrome extension from scratch** (`[USER]/[REPO]`). It is [SHORT_DESCRIPTION], built with [STACK]. It consumes [CONSUMED_API]. **It is published on the Chrome Web Store and has users.**

**Main problem:** [MAIN_PROBLEM] (for example, many people install it and few keep using it). Understanding why and fixing it is as important as the technical work.

I want a clean start:

- Wipe the entire Git history.
- Recreate the GitHub repository, **[PUBLIC_OR_PRIVATE]**, organized and well presented.
- Audit the code, the UX/UI and user retention.
- Analyze the market and the context of its users.
- Propose an alternative theme (light or dark) and new features.
- Leave an improvement backlog in Linear, detailed enough that nobody gets confused while resolving it.

Work in phases. **At every point marked with ⏸️, stop, show me what you have and wait for my answer before continuing.**

## General rules

- **Nothing breaks for the users who already have the extension installed.** None of the following changes without asking me first:
  - The manifest's `permissions` and `host_permissions`. If a permission that shows a warning to the user is added, Chrome disables the extension until they accept it. Some permissions, such as `alarms`, show no warning; even so, any new permission goes to a decision, stating whether it shows a warning or not.
  - The extension's `name`.
  - The keys and shape of the data saved in `storage` ([STORAGE_KEYS]). If they change, users lose their preferences. If a change is necessary, it is done with a migration.
  - The way the API is consumed, which has its own contract.

  Adding new keys to `storage` (for example, to save the light or dark theme) is allowed, because it doesn't affect existing ones. Any other change to these points goes on the **needs a decision** list.
- **The API is not touched from here.** It is another repo with its own backlog. If the audit finds something that should be fixed there, note it on a separate list, **for the API**, and don't resolve it here.
- **Chrome Web Store listing:** any text that might end up in the listing must follow the store policies. It must not enumerate lists of keywords or acronyms, because that can be treated as spam.
- Outside of that, you have full freedom to propose structural changes, refactors, dependencies, configuration and tooling.
- Until phase 4 you do not modify the application code. You only prepare the repo, audit and write documentation.
- The new repo will be **[PUBLIC_OR_PRIVATE]**:
  - The README, CLAUDE.md and AGENTS.md are in [DOCS_LANGUAGE].
  - Commit messages, the description and the topics are in [REPO_LANGUAGE].
  - The Linear issues and the tutorial are in [ISSUE_LANGUAGE].
- **Do not add a LICENSE file** without asking me.
- Use `gh`, which is installed and authenticated on my Mac, for everything related to GitHub. The global Git identity is already configured; don't change it.
- If you find a real exposed secret, whether a credential, an API key or a token, **stop and tell me immediately**, because it will need to be rotated.

---

## Phase 1: backup and clean copy

Work inside the folder you are run from. If I already cloned the repo and I'm inside it, skip the clone in step 3 and work right here.

1. **Back up the old repo, outside the project.** Create `~/Backups/[REPO]-old-YYYYMMDD/` and store in it:
   - A full mirror: `git clone --mirror https://github.com/[USER]/[REPO].git ~/Backups/[REPO]-old-YYYYMMDD/[REPO].git`
   - The issues and PRs exported to JSON: `gh issue list --state all --limit 1000 --json ...` and `gh pr list --state all --limit 1000 --json ...`.
   - The repo's current settings: `gh repo view [USER]/[REPO] --json description,homepageUrl,repositoryTopics,visibility`.
   - If the repo has GitHub Pages enabled, check it with `gh api repos/[USER]/[REPO]/pages`. If it responds, **stop and tell me before continuing**, because deleting the repo would take that page down.
2. **Search the old history for secrets.** Use `gitleaks` if it's installed; if not, use `git log -p --all` and search for patterns such as `KEY`, `TOKEN`, `SECRET`, `PASS`, `client_id`, `refresh_token` and `.env` files. Look especially for Chrome Web Store API credentials, which are used to publish from the terminal.
3. **Working copy:** `gh repo clone [USER]/[REPO]`, then enter the folder.
4. **Remove every trace of Git:**
   - Delete the `.git/` folder with `rm -rf .git`.
   - Find and delete any other `.git` or `.gitmodules` in subfolders.
   - Search the code and documentation for references to the old history and remove or rewrite them: old Linear issue IDs, PR numbers, old branch names, and links to commits, PRs or issues in the old repo.
   - **Keep** `.gitignore` and the project's configuration.
5. **Verify that the clean copy works:** run `npm ci`, `npm run lint`, `npm run compile`, `npm test`, `npm run build` and `npm run zip`, and note the results.
6. **Scan the clean copy for secrets** before the first commit exists: confirm there are no `.env` files with real values and no credentials written in the code.

⏸️ **Stop** and show me:
- The backup path and what it contains.
- Whether GitHub Pages was enabled.
- The result of the secret search in the old history and in the clean copy.
- Which Git traces you removed.
- The result of the verification commands.

---

## Phase 2: audit (without modifying code)

### Step 0: understand the project before giving opinions

- Read `README.md`, the WXT configuration, the store listing texts and assets, the privacy policy and the extension code.
- WXT and Manifest V3 change often. Before claiming anything about the manifest, the entrypoints or storage, check the documentation for the installed WXT version, in `node_modules/wxt/` or on wxt.dev.
- Review the generated manifest in `.output/chrome-mv3/manifest.json` after the build.
- Run `npm audit` and `npm outdated`.
- **Usage data:** ask me for the Chrome Web Store Developer Dashboard data: installs, weekly active users, uninstalls over time, ratings and reviews. If I don't have them at hand, continue without them and mark the conclusions that depend on that data as "to be confirmed".

### Areas to review

Look for real problems in this project, not a generic checklist.

**Security and privacy**
- That the permissions are the minimum needed and that the generated manifest doesn't include anything extra.
- The Content Security Policy in the generated manifest.
- How data coming from the API is handled: that it is never rendered as HTML and that it is validated before use.
- That the privacy policy matches what the extension actually does. Also check for duplicated, outdated copies.
- What happens if the API responds with an error, invalid JSON or a partial response.

**Compatibility with current users**
- The `storage` keys and their shape: whether a future change could wipe preferences, and whether there is versioning or migrations.
- How the extension is versioned (`version` in `package.json`) and which changes would require publishing a new version on the Web Store.

**Dependencies**
- Vulnerabilities, separating those that reach the published package from those that only affect development.
- Unused or badly outdated dependencies, stating the risk of each major upgrade.
- Which Node version is used and whether it is pinned in `.nvmrc` or `engines`.

**Code quality and structure**
- Dead code, duplication, weak types (`any`, casts, `!`) and inconsistent error handling.
- Typical patterns of AI-generated code: unnecessary abstractions, redundant defensive code, files nobody imports, and comments that don't match the code.
- Duplication with the API repo: types, labels and formatting. Check whether the extension shares known API bugs or handles them correctly.
- Important untested cases, especially API consumption, calculations and preferences.
- Support for other browsers: whether it works or whether it should be removed.

**Performance**
- The size of the package and the popup: fonts, animations and styles.
- The time until data shows when the popup opens, and the use of the local cache.
- How many calls to the API each popup opening makes.

**Retention and first experience (the main problem)**

Investigate why the main problem happens. Lay out concrete hypotheses, each with evidence from the code, the Web Store listing or the usage data. Check at least these points:
- **What happens right after install.** Chrome doesn't pin a new extension's icon to the toolbar: it stays hidden in the extensions menu (the puzzle-piece icon). Does the extension tell the user how to pin it? Does it open a welcome page with `runtime.onInstalled`, which requires no permissions?
- **What the user sees the first time** they open the popup: load time, empty or error states, and whether it's clear what it does and what can be configured.
- **Whether the extension gives reasons to come back.** Evaluate whether the icon could show a useful value in the badge, stating what permissions or background processes it would require.
- **Whether the Web Store listing promises something different** from what the extension delivers.
- **How to measure without invading privacy:** options such as a survey URL on uninstall (`runtime.setUninstallURL`, no permissions) or anonymous metrics. Any form of measurement requires a decision and an update to the privacy policy.

**UX/UI (with the installed skills)**

Do a full review of the popup's interface using the design skills available in Claude Code, in critique-only mode, without applying changes:
- `/ui-ux-pro-max`: visual hierarchy, readability, spacing, states (loading, error, empty and outdated), accessibility (contrast, focus and keyboard) and micro-interactions.
- `/impeccable-design-polish` (or whichever Impeccable commands you have installed): detail and polish audit and critique.
- `/frontend-design`: visual direction and consistency with the product's identity.

Before starting, list which design skills you have available. If any of these isn't installed, tell me and continue with the ones that are.

Review the popup by actually opening it: run `npm run dev` and take screenshots with Playwright to evaluate what the user sees, not just the code. Also review the popup's size and the main flows.

**Alternative theme**

If the extension only has one theme, propose the missing one (light or dark):
- A palette equivalent to the current tokens, with accessible contrast (WCAG AA) and the same identity.
- How the theme is chosen: follow the system theme (`prefers-color-scheme`), allow changing it by hand and save the preference in a new `storage` key.
- How it is implemented on top of the current style tokens without duplicating components.

Include it as issues within the plan, split into small parts.

**Market and user context**

Research the market for [TOPIC_AND_COUNTRY] on the web, with current sources, citing them. If it's installed, use the `/market-research` skill. Look at:
- **The current context:** what has changed in recent months and which relevant decisions or announcements are coming up. Use only data and sources; no political opinions.
- **What users need today** in that context. Identify the main groups: what do they check, how often, and what decisions do they make with it?
- **The competition:** other extensions, apps and sites that solve the same need. What they offer, what their reviews say, what they're missing, and how this extension can stand out.
- **Key dates and events** that drive spikes of interest. Could the extension alert users or highlight something at those moments?

Connect each conclusion to a concrete opportunity for the extension. Those opportunities feed the new features list. If any of them requires data the API doesn't provide today, also note it on the **for the API** list.

**New features**

Propose 5 to 10 new features, prioritized by their impact on retention and backed by the market analysis. For each one, state:
- What user problem it solves.
- How it helps people come back to the extension.
- Its size (S/M/L).
- What new permissions it would require, whether they show a warning, and whether it requires changes to the API.

Some ideas to evaluate, not mandatory: a value in the icon's badge, configurable alerts, a mini chart, copying a value with one click, the user's saved data and a welcome page.

These features **don't enter the plan automatically**: they go on a separate list so I can choose which ones become issues.

**Repository organization and tooling**
- **CI.** If there is none, propose GitHub Actions with lint, compile, test, build and zip. If useful, the zip can be kept as a downloadable artifact ready to upload to the Web Store.
- **Pre-commit hooks.** Evaluate using Husky and lint-staged.
- What is missing for the repo to be organized: a PR template, Dependabot, `.nvmrc`, `engines`, a release checklist, etc.
- What is worth adding in `.claude/`: commands, subagents, hooks and permissions in `settings.json`. Only propose what adds real value.

### Rules for findings

- Every finding comes with **evidence**: file and line, command output or a reproducible case. If you couldn't verify it, leave it out or mark it as "to be confirmed".
- Classify each finding by severity: critical, high, medium or low.
- If something looks like a problem but has a documented reason, discard it and note it on a discarded list.

⏸️ **Stop** and show me:
- A summary of the audit.
- The **retention diagnosis**: your hypotheses ordered by likelihood, with their evidence, and which issues in the plan address each one.
- The most important **UX/UI** findings, with the screenshots you took (give the path of each one).
- The **alternative theme** proposal: the palette and how the theme is chosen.
- A summary of the **market analysis**: the context, the needs found, the competition and the opportunities, with their sources.
- The list of proposed **new features**, each with the market opportunity or retention hypothesis that justifies it, so I can choose which ones go in.
- The **issue plan** as a table with these columns: order, title, severity, area, affected files, size (S/M/L), dependencies, and whether it requires publishing a new version on the Web Store.
- A proposal of **milestones** to group those issues, with no issue blocked by another in a later milestone.
- The **needs a decision** list.
- The **for the API** list: what needs fixing in that repo, not here.
- The **discarded** list.

---

## Phase 3: README, CLAUDE.md and AGENTS.md (before the first commit)

Write these files so the repo starts out organized. They must describe the project **as it is today**, not as it will be after the improvements.

- **README.md**
  - What the extension is and who it's for.
  - The link to the Chrome Web Store listing. If it isn't in the repo, ask me for it.
  - A screenshot.
  - The features.
  - Which API it consumes and where the data comes from.
  - The stack.
  - How to run it locally and load it unpacked in Chrome.
  - The available scripts and how to run the tests.
  - **How to publish a new version** on the Chrome Web Store, step by step: bump the version, generate the zip, upload it, and what not to put in the listing.
  - No fake badges or filler sections.
  - Keep what is still useful from the current README, condensed.
- **AGENTS.md**: instructions for any AI agent, concise and accurate.
  - Context and stack.
  - **The rule of not breaking current users**, in a prominent place: permissions, name, `storage` keys and consumption of the API.
  - The verification commands.
  - What to always do, what to ask about first and what never to do. "Never" includes writing lists of keywords or acronyms in the Web Store listing.
  - A folder map.
  - The note to check the documentation for the installed WXT version before changing the manifest or the entrypoints.
  - It must match the code exactly, without inventing anything.
- **CLAUDE.md**: imports `@AGENTS.md` and adds only what is specific to Claude Code, if anything.

⏸️ **Stop** and show me the three files for approval.

---

## Phase 4: delete the old repo and create the new one

1. ⏸️ **Ask me for explicit confirmation** before deleting the old repo. Remind me that the backup is in `~/Backups/...`. I can delete it myself from the web (Settings → Danger Zone → Delete this repository); in that case, wait for my message and verify with `gh` that it no longer exists. If I'd rather you delete it, run `gh repo delete [USER]/[REPO] --yes`. If `gh` doesn't have permission, ask me to run `gh auth refresh -h github.com -s delete_repo`.
2. **Initialize Git:**
   - Run `git init -b main`.
   - **Before any `git add`**, add the line `tutorial/` to `.git/info/exclude`, to keep it as a local-only folder.
   - Create the empty `tutorial/` folder.
   - Verify with `git check-ignore -v tutorial/` that it's ignored.
3. **First commit:** `git add -A`. Check with `git status` that nothing improper gets in: `.env*` files with values, `node_modules`, `.output`, `.wxt`, generated zips or `tutorial/`. Then commit with the message `Initial commit`.
4. **Create the new repo:** `gh repo create [USER]/[REPO] [VISIBILITY_FLAG] --source=. --remote=origin --push`, and add a one-line description.
5. **Set up the "About" section and settings:**
   - `gh repo edit` with:
     - `--homepage` pointing to the Chrome Web Store listing.
     - A clear description.
     - 8 to 12 relevant topics, for example `chrome-extension`, `wxt`, `manifest-v3`, the rest of the stack and the extension's subject.
     - `--enable-wiki=false`.
     - `--enable-projects=false`.
     - `--delete-branch-on-merge`.
     - Only squash merge enabled.
   - Try to create, with `gh api`, a ruleset for `main` that requires a PR to change it (no mandatory approvals, because I work alone) and blocks force pushes and deletion of the branch. **Don't require CI checks yet, because the CI doesn't exist yet**; the CI issue adds them.
   - On private repos, rulesets may require a paid GitHub plan. If the API rejects it because of the plan, don't insist: note it in the summary and adjust the issues that depended on it.
6. ⏸️ **Stop** and tell me what I must do by hand:
   - **Linear:** give the Linear app on GitHub access to the new repo (GitHub → Settings → Applications → Linear → Configure) and confirm that Linear's GitHub integration shows it, so that branches and PRs get linked automatically.
   - **Chrome Web Store:** deleting the repo doesn't affect the listing or the users. Confirm that the listing's support or homepage URL didn't point to the old repo. If it did, tell me what to change in the Developer Dashboard.

---

## Phase 5: Linear project, milestones and issues

1. Find the old project in Linear. If it exists and isn't archived, **archive it**; if the tool doesn't allow it, tell me.
2. Create a **new "[EXTENSION_NAME]" project** in the [LINEAR_TEAM] team, with a short description, the link to the new repo and the rule of not breaking current users.
3. Use the labels that already exist in the team and create the missing ones: `audit`, `security`, `dependencies`, `quality`, `performance`, `tooling`, `repo`, `documentation`, `ux`, `retention` and `feature`, plus `web-store` if it's useful for the issues that require publishing. New features get `feature` instead of `audit`.
4. Create the **milestones** approved in phase 2, with no target date and a one-line description each.
5. Create **one issue per change approved** in phase 2, including the new features I chose, **in the exact order of the plan**, so that their identifiers end up in execution order. Each one equals one branch and one PR that can be reviewed in about 15 minutes, with a diff ideally under 300 lines; if it's bigger, split it.
   - Status: the first issue in Todo and the rest in Backlog.
   - Assign them all to me.
   - Estimates in points: S=1, M=2, L=3. The tutorial is an L.
   - Priority based on severity: critical → Urgent, high → High, medium → Medium, low → Low. The tutorial has no priority.
   - Assign each issue to its milestone.

### Required format for each issue

An agent will resolve each issue from its identifier. That is why each one must be understandable on its own, with no extra context.

**Title:** short, in the imperative and without the plan number.

**Description** with these sections, in this order:

1. **Simple explanation.** Three to five lines for someone who **doesn't know how to program**. They explain what the problem is, why it matters and what the extension or its users gain when it's solved. No technical jargon; if a term is unavoidable, explain it with an everyday analogy.
2. **Technical context.** The exact problem and why it happens.
3. **Evidence.** Files and lines, or command output.
4. **Proposed solution.** Concrete, numbered steps, with the files to create or modify. Without writing the full code.
5. **Out of scope.** What this issue must NOT touch.
6. **Acceptance criteria.** A verifiable list that always includes:
   - `npm run lint`, `npm run compile`, `npm test` and `npm run build` pass.
   - The protection tests (see "Order") pass **without having been modified**, except in the issue that creates them.
   - If the issue changes what README.md or AGENTS.md describe, both are updated.
7. **How to verify.** The commands or manual steps, including loading the unpacked extension in Chrome when it applies.
8. **Impact on current users.** Permissions, `storage` and the API: "None", or an explanation.
9. **Does it require publishing a new version on the Web Store?** "Yes" or "No", with the reason.
10. **Dependencies.** Which issues must be finished first.

In addition, each issue has:
- The `audit` label and the label for its area.
- "Blocked by" relations according to its dependencies.

### Order

1. **First issue, mandatory: CI and protection tests.**
   - GitHub Actions with lint, compile, test and build on every PR and on `main`.
   - Tests that fail if the generated manifest's `permissions`, `host_permissions` or `name` change, or if the `storage` keys change.
   - Tests that verify the extension still understands the API contract, with fixtures matching its real responses.
   - At the end, if the GitHub plan allows it, add the CI checks to the `main` ruleset as required.
   - All other issues are blocked by this one.
2. Security and privacy, from highest to lowest severity.
3. **Retention and first experience:** what addresses the most likely hypotheses in the diagnosis.
4. **UX/UI and alternative theme.**
5. Tests for critical parts, repo organization and agent tooling.
6. Performance.
7. Code quality and documentation.
8. Chosen new features, ordered by their impact on retention.
9. **Last issue: local tutorial to replicate the extension** (see below).

### The tutorial issue (special)

Suggested title: "Write the local tutorial to replicate the extension from scratch". It is blocked by all the others, because it documents the final state of the project. Its description must say the following explicitly:

- **This issue has NO branch, commit or PR.** Everything is written in the `tutorial/` folder at the project root, which is excluded in `.git/info/exclude` and **must never enter Git**.
  - Before starting and when finished, verify with `git status` and `git check-ignore -v tutorial/` that the folder is still ignored.
  - Do not move the exclusion to `.gitignore`.
  - When finished, the issue is closed by hand.
- The goal is for me to be able to **replicate the extension from scratch**, like a step-by-step course, across several numbered Markdown files (`01-...md`, `02-...md`, ...). It must cover:
  - The prerequisites.
  - What a Manifest V3 Chrome extension is and what WXT does.
  - How to create the project.
  - The manifest and permissions, and why each extra permission affects users.
  - Consuming the API.
  - Local storage of preferences and the cache.
  - The components, the themes and the animations.
  - The extension's main logic.
  - The tests.
  - The CI.
  - How to package and publish on the Chrome Web Store, and how to avoid rejections.
  - The workflow with Linear, branches and PRs, and the Claude Code setup (CLAUDE.md, AGENTS.md and `.claude/`).
  - At every step, the **why** behind each design decision.
- Teaching style:
  - Explain every new concept in simple language before using it.
  - Explain each command separately (what it does and what it's for here) before showing them combined.
  - Always show a concrete example in a code block, referenced from the text, as in a programming book.

---

## Wrap-up

⏸️ Before creating the issues, show me the complete draft of one of them to validate the format. With my approval, create the rest. When finished, show me:

- The link to the new repo and to the Linear project.
- The list of issues created, in execution order, with their identifier, title, milestone, priority, estimate, blockers and whether they require publishing on the Web Store.
- Which issues address the retention problem and how we'll know whether they worked.
- The **for the API** list, so I can decide whether to take it to that project.
- The pending manual actions: Linear, the Chrome Web Store and secret rotation, if you found any.
