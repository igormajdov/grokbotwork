# grokbotwork: notes for agents

> **Several AI agents share this repository.** Read "Working with several AI agents" at the end of this file before you change anything.

Public repository of generic assistant templates (see [README.md](README.md) for the folder layout). Everything here is public: no personal data, real business names, accounts, menus, phone numbers or private links. Templates stay generic; users add their own details after install.

## Working with several AI agents

Shared multi-agent standard v1 (2026-12-20, branch names updated 2026-12-23). The same section is in every one of the owner's repositories, so an agent that learns it once can work anywhere.

This repo is shared by Claude, Codex (ChatGPT), Grok, Cursor and any other agent the owner starts. **This file is the one source of rules.** CLAUDE.md, GROK.md and similar files only point here. If a tool-specific file disagrees with this one, this one wins.

**Lanes, not walls.** There are no fixed lanes here. Any agent may pick up any task the owner gives it.

### Before you start

1. Run `git fetch origin` and branch from the latest `origin/main`. Look at open pull requests and issues for work on the same files.
2. Claim the work before editing: comment on the issue (open one if there is none) with `CLAIM | agent | task | branch | files`. Name the agent even though every agent uses the same GitHub login. If another agent has an open claim or open pull request on the same files, do not start; ask the owner.
3. Use one branch per change. **Its name starts with the GitHub issue number**, whether the issue is a story, a bug or a chore: `<issue>-<agent>-<short-name>`, for example `12-claude-login-screen` or `57-codex-export-crash`. If the task has no issue, open a small one first. Do this even if your session was given another branch name; only if pushing the numbered name is refused, use the given one and put the number in the pull request title, like `(#12)`. Never commit straight to `main`.

### While you work

- Keep the change small and inside the files you claimed. No unrelated reformatting. Never rewrite or force-push another agent's branch.
- Do not keep progress notes in a shared status or handoff file; two agents editing it at once collide. Status goes in the pull request description and on the issue.

### When you finish

1. Open one pull request per change against `main` and fill in the template: which agent, what changed, how you tested it, what is left.
2. Run the checks below and say in the pull request which passed, failed or were skipped.
   - There are no automated checks yet. Check by hand that a new assistant follows the layout in README.md (`assistants/<id>/README.md`, `skills/<skill-name>/SKILL.md`, `prompts/`), that README.md's table has its row, and that nothing personal was added.
3. Leave the pull request for the owner. An agent never approves or merges its own pull request. A review by another agent is advice, not approval; Codex reviews only when someone comments `@codex review`.
4. Comment on the issue when you stop (done, blocked or handed back) and release the claim.

### Releases and rollback

- When `main` is in a good state and the owner asks, tag it with an annotated tag `stable-YYYY-MM-DD` (add `-2` for a second one that day) and publish a GitHub Release from it that says what is in it and which checks passed.
- To go back, follow [ROLLBACK.md](ROLLBACK.md): a normal pull request that restores the files from a tag. Never force-push, and never move or delete a tag.

### Never without the owner's OK at the time

- Merge or push to `main`, force-push, or delete branches or tags.
- Deploy, publish or release anything.
- Start paid builds or anything else that spends money.
- Change repository settings, secrets, branch protection, Actions permissions or webhooks.
- Contact anyone, post publicly, or paste private repository content into an outside tool or model that the owner has not set up.
- Commit secrets, tokens, `.env` files, or personal or customer data.

Agents work only when the owner starts them. No scheduled or always-on agent runs unless the owner turns them on.
