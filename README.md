# Agent Prompt Builder (Personal)

A desktop tool that builds structured, repeatable prompts for my own projects: any language, a named agent team, GitHub included. Every request is saved, so I can recall it, update it, roll back to an earlier version, or copy it to another project.

```
python AgentPromptBuilder.py        (or double-click "Run AgentPromptBuilder.bat")
```

Only the Python standard library is needed (tkinter and sqlite3 ship with the Windows installer).

## Quick start
1. **Settings...**: enter your name. **GitHub...**: enter your GitHub username, and a token if you use one (see [Linking your personal GitHub](#linking-your-personal-github-one-time-about-5-minutes)).
2. **Project > New...**: pick the repo folder (for a new project, the folder to create), language, framework and base branch. Leave the build / test / lint commands blank to use the language defaults.
3. Pick a **Task type** and a **Target**, fill in the details, and check the **Agent team** and **Steps**.
4. **Copy to clipboard** and paste into Claude Code. Copying also saves the request.

## How it's organized

| Piece | What it does |
|---|---|
| **Project** | A saved profile: repo folder, GitHub `owner/name`, base branch, main + other languages, framework, commands, rules file (`CLAUDE.md`), conventions (replace the language's generic ones), branch names, run mode, and project rules that go into every prompt. |
| **Run mode** | Per project. **Stop for me** (the default): the agent asks its questions and waits, and leaves the merge to you. **Unattended (start to merge)**: for working a queue of tickets with nobody watching. The agent never waits for an answer (it records its assumptions in the PR body), and a **Merge** step squash-merges its own PR, pulls the base branch and deletes the local branch. It still stops for an empty or self-contradicting request, real data, production, secrets, destructive actions, or a fix that failed twice. The warning bar flags any step set to *Me (manual)*, since that would stop the run. |
| **Branch names** | Per project. **Dated** names blank branches `YYYY-MM-DD_Title_Words` in every task type; otherwise each task type's own style applies. |
| **Request** | One piece of work. The dropdown lists the project's requests (`#id title / task type / status`). **New request** starts a blank one, and the first **Save** or **Copy** creates the record. |
| **Status** | Draft, Ready, In progress, Waiting on me, In review, QA, Done or Abandoned. Changing it updates the record immediately. |
| **Task type** | What kind of work it is (see the table below). Switching task type keeps every value the new type also uses. |
| **Target** | Who runs the prompt. **Claude Code** gets subagent instructions; **Codex / agentic CLI** plays the roles in sequence; **Chat / API** and **Local model** can't run anything, so steps that need tools become *Me (manual)* and the agent gives you the commands. |
| **Capabilities** | What the agent can do right now. A step tied to a capability that's switched off defaults to **Me (manual)**. |
| **Agent team** | Named agents with a role (lead, coder, reviewer, QA, security, docs, ops, architect) and an optional model. Presets: Solo, Coder + Reviewer, Full team, Bug hunt, Review pair, Game studio, and two cost savers (see [Saving tokens](#saving-tokens-model-routing)). With more than one agent, the prompt gets a Team table and each step names its agent. |
| **Steps** | Each step goes to an agent, **Me (manual)**, **Already done** or **Skip**. Steps default to the agent whose role matches the step. **I already branched** marks the git setup steps done. |
| **Warnings** | The red line lists anything that would make the agent guess: no project, no title, nothing filled in to say what to do, duplicate agent names, `{placeholders}` that are still empty, hand-off notes that say you branched while the branch steps are still assigned, or *Me (manual)* steps in an unattended run. |

## Saving tokens: model routing

Every step in `templates.json` is one of three kinds of work: **trivial** (a few commands, such as branching, committing, pushing, opening a PR or reading a PR), **mechanical** (build and test runs and CI checks, where the output is long and only a short result is needed), or **judgment** (everything else, the default). Two roles route steps by that kind:

| Preset | Team | Who does what |
|---|---|---|
| **Cost saver - Opus lead** | Morpheus lead `opus`, Trinity reviewer `opus`, Tank ops `sonnet` | Morpheus makes every decision and does the judgment and trivial steps itself. Mechanical steps are offered to Tank, which only runs exact commands, gathers data, copies files and posts text Morpheus wrote; Morpheus keeps the step whenever delegating wouldn't save tokens. Tank reports failures, and Morpheus fixes them; anything Tank can't do goes back to Morpheus, never to you. |
| **Cost saver - Sonnet lead** | Morpheus lead `sonnet`, Oracle architect `opus`, Trinity reviewer `opus` | Morpheus coordinates and does the trivial and mechanical steps. Judgment steps that would land on the lead or on a missing coder go to Oracle, which stays alive between steps (SendMessage) so it doesn't re-read everything. Anything Morpheus can't do goes to Oracle, never to you. |

### Starting model

Every task type has a **Starting model** field: **Team decides** (the default), **Opus 5.5** or **Sonnet 5.5**. It's the model you'll paste the prompt into. Picking Opus or Sonnet loads that model's Cost saver team. Opening a saved request doesn't reload it, so a team you edited stays as you saved it. For Claude Code, the warning bar flags a team whose lead doesn't run on the starting model. Targets that can't start subagents (Codex, chat, local) ignore it. The mapping lives in `start_models` in templates.json (`lead` model and `preset`).

The **Delegation (cost control)** section always comes from the team's ops / architect agents, so it always matches the Team table. The final table shows each step's agent and model.

- **Start the session on the lead's model.** The prompt can't change the session's model. It only picks the models for subagents.
- **Which one to use:** the Sonnet lead is usually cheaper on routine, well-defined requests. The Opus lead holds up better on ambiguous or long, multi-rule requests, because the main loop is what follows the procedure. Run a few similar requests each way and compare usage, and count any rework against the cheaper run.
- Subagents start cold, so delegating a 2-3 command step costs more than doing it inline. That's why trivial steps stay with the lead.
- Writing code, designing tests and deciding why something failed are never delegated to the cheap model.
- Models only matter for **Claude Code**: on other targets one model plays every role, and the warning line says so.
- Tick the **Save team as agent files** step to write the team to `.claude/agents/*.md` (with each `model:`), so later sessions can reuse it.

## Saving, recalling and reusing

| Button | What it does |
|---|---|
| **Save** (Ctrl+S) | Adds a new **version** to the current request: the whole form (task type, target, values, team, step owners) plus the exact prompt text. Nothing is overwritten. |
| **Save as new request** | Saves the form as a separate request in the same project. |
| **Copy to project...** | Starts a new request in another project from this one, with that project's repo, language and commands. Optionally clears issue, branch, PR, test scenarios and hand-off notes. Step owners go back to their defaults. |
| **History...** | Every version of the request. **Restore into form** loads one as unsaved changes; Save makes it the newest version. |
| **Library...** | Every request in every project. Search by title, project, task type, status or anything in the prompt text. Open, Copy to project or Delete. Done and Abandoned are hidden unless ticked. |
| **Export .md** | Writes the prompt to `Prompts\`. |

**Hand edits.** As soon as you type in the preview it's **locked**, and form changes stop overwriting it. Save stores the edited text and flags the version; reopening it asks whether to restore the edited text or rebuild from the form. Untick **Keep my edits** to rebuild.

**Very long lines.** A line over 2,000 characters (a pasted base64 image, minified code) doesn't wrap in the form, preview or History; it runs off the right edge. Tk lays out a wrapped line again from its start on every keystroke and scroll, so one such line used to make the whole window crawl. The text itself is unchanged. An agent can't view a base64 image pasted into a text prompt anyway, so it's usually better to save the image and give its path.

All data is in `prompts.db` (SQLite) beside the script. Back that file up. `config.json` only remembers the last project, request, target, capabilities, window size and your settings.

## Task types (templates.json)

| Task type | Flow |
|---|---|
| New software - create a project | requirements check -> scaffold the folder, git, README, LICENSE, `CLAUDE.md` -> architecture -> build, test, review, QA -> `gh repo create` -> optional CI and `.claude/agents` files |
| Feature - add new | branch -> plan -> implement + tests -> review -> QA -> PR -> CI |
| Feature - change existing | find every usage first -> change -> update the tests that encoded the old behavior -> review, QA, PR |
| Feature - replace old with new (keep old alive) | map the old feature -> build the new one behind a switch (default: old) -> parity tests -> deprecate without removing -> document switching, rollback and removal |
| Bug - fix a known bug | failing test first -> root cause -> smallest fix -> regression test -> review, QA, PR |
| Bug hunt (multiple reviewers) | independent reviews -> consolidate (confirmed = two reviewers or reproduced) -> verify -> ranked report -> fixes only after you pick |
| QA - test plan and acceptance | make the criteria testable -> test plan table -> automate -> run -> verdict; QA doesn't fix code |
| Dependencies - update / replace obsolete packages | baseline -> inventory (outdated, deprecated, CVEs, replacements) -> your OK -> update in groups -> migrate code -> compare with the baseline -> PR |
| PR review - my code or another agent's | read, build and test the PR -> reviewers -> one merged review posted as COMMENT -> verdict |
| Refactor / cleanup | baseline tests -> small steps, green after each -> review confirms no behavior change |
| Spike / research | compare the options, optional throwaway prototype, recommendation and the next request to create |
| Release | version -> changelog -> bump -> PR -> tag + `gh release` after the merge |
| CI / build setup | GitHub Actions build + lint + test workflow, suggested branch protection |
| Pick up where I left off | check the current state -> do the next thing |
| Taskmaskitator - board change (server + page) | For the Taskmaskitator repo only (dated branch): pull `main` -> plan -> change `server.py` and `index.html` together -> pytest (Azure stubbed) -> live check on the repo's own test data (port 8802, never the real board on 8765) -> review, QA -> docs (CHANGELOG, README, AGENTS.md) -> progress log -> commit, push, PR -> stop so I can test and merge, or with an Unattended project, squash-merge, pull `main`, run `deploy.bat` to copy the code to production and report whether production needs a restart (`server.py` changed) or only a page reload |
| Claude Office Workers - theme / feature / fix | For the ClaudeOfficeWorkers repo only (Cost saver - Opus lead team, `YYYY-MM-DD_Short_Description` branch): pick **Kind of change** (Theme, Feature or Bug fix) for its checklist -> pull `main`, branch -> list problems and plan (waits for my OK only when attended and not Small) -> change `index.html` (and `server.py`) -> `py_compile` and a check on test port 8790 (never the real office on 8777) sized by **Change size**: Small checks what changed, Normal the themes it touches, Large every theme -> review (one round when Small) -> README / AGENTS.md where they changed -> commit, push, PR, CI. Attended: rebuild `ClaudeOffice.exe` and stop for my test before committing; Unattended (how the project is set): no exe build before merge (CI builds it), squash-merge once CI passes, then build on `main`, copy ClaudeOffice / CursorOffice over the production folders (restarting whichever was running) and report |
| Schwab Trading Platform - feature / fix / cleanup | For the SchwabAdvancedTradingPlatform repo only (Full team, dated branch): pick **Part of the platform** (App, Database, Bots, Neural network or Several parts) and **Kind of change** (Feature, Bug fix or Cleanup) for their rules -> pull `main`, branch -> plan (says what could reach Schwab or the real database) -> change -> the part's tests and build check -> try it in Demo -> review, QA -> docs -> commit, push, PR -> stop. It never calls Schwab, touches the real database, publishes, deploys or merges, in any run mode: I merge it. |
| Game studio - full team work item | For one playable piece of a game (Game studio team, dated branch): checks the start time in the project rules -> design -> plan with one owner per file -> test plan before code -> gameplay, frontend, backend and art -> integrate -> build and export -> game test, reviews and rules check -> QA verdict -> `docs/DEV_LOG.md` -> commit, push, PR -> stop so I can play it. 15 named members, at most 4 running at once. The network coder and tester work only when **Multiplayer** is set |

You can edit `templates.json` without touching the code:
- **Steps** come from `step_library` and are reused by name (`"review"`), or overridden in place (`{"use": "review", "text": "..."}`).
- **`fields`** with a `section` get their own heading in the prompt. Fields with `clear_on_copy` are cleared by Copy to project. `choice` fields can add a rule for the selected option.
- A template's **`branch_style`** set to `"dated"` names a blank branch `YYYY-MM-DD_Title_Words` instead of `<prefix>/<request id>-<title>`. A project's **Branch names** set to Dated does the same for every task type.
- Steps and rules (a rule can be a plain string or `{"text": ...}`) can carry **`when`** / **`unless`** (shown only when that value is set / not set; an Unattended project sets `unattended`, and a Small or Large **Change size** sets `small` or `large`) and an **`unattended`** text that replaces `text` in an unattended run. The `merge` step is `"when": "unattended"`, so it only appears for Unattended projects.
- **`languages`** hold the default build / test / lint / outdated commands and conventions.
- **`roles`**, **`team_presets`**, **`targets`**, **`capabilities`** and **`global_rules`** are all plain JSON.
- A step's **`work`** (`"trivial"` or `"mechanical"`; blank means judgment) drives the cost routing. **`delegation`** holds the Delegation section's text for the `ops` and `architect` roles (`{ops}` and `{architect}` become the agents' names).
- **Placeholders**: any field or project key, plus `branch`, `request_id`, `compare_link`, `commit_type`, `issue_ref`, `team_names`, `today`, `project_name`, `build_cmd`, `test_cmd`, `lint_cmd`, `run_cmd` and `outdated_cmd`.

`engine.py` builds the prompt and has no UI, so a future API harness can import it and produce the same prompts. `store.py` is the only code that touches the database, so the local board system can replace it later by implementing the same methods.

## Linking your personal GitHub (one-time, about 5 minutes)

1. Install the GitHub CLI: `winget install --id GitHub.cli`. Then close and reopen the terminal.
2. Log in with `gh auth login`. Choose **GitHub.com -> HTTPS -> Yes (authenticate Git) -> Login with a web browser**, then enter the one-time code it shows.
3. Let git use the same login: `gh auth setup-git`.
4. Check it worked: `gh auth status` should show your account and scopes `repo`, `read:org`, `workflow`. If `workflow` is missing, run `gh auth refresh -s workflow`. Without it the agent can't push changes to `.github/workflows`.
5. Test it: `gh repo list --limit 5`.

### Using a token instead (the **GitHub...** button)
If you'd rather use a personal access token, or need one for a second account, open **GitHub...** in the app:
1. **Create a token on GitHub...** opens the token page. A fine-grained token needs **Contents**, **Pull requests**, **Workflows** and **Metadata** access to your repos (plus **Administration** if agents should create repos). A classic token needs `repo`, `workflow` and `read:org`.
2. Enter the username, paste the token and click **Save token**. It goes into **Windows Credential Manager** (encrypted under your Windows login, listed as `AgentPromptBuilder:github:<username>`). It's never written to `config.json`, `prompts.db` or a prompt. Saving also runs **Test**, which shows who the token belongs to, its scopes and its expiry.
3. Click **Log gh in with it** to hand the token to the GitHub CLI (gh keeps its own copy). For the main account this also sets git to use gh. **gh auth status** shows what gh is logged in as.

Agents never read the stored token. They use the gh login, and the reviewer account is used as `GH_TOKEN="$(gh auth token --user <reviewer>)" gh ...`, so the token never appears in a prompt or transcript. Don't put a token in a `GH_TOKEN` environment variable as well: gh would use it in place of the stored logins.

That covers what the templates use: `git push`, `gh repo create`, `gh pr create`, `gh pr review` / `gh api .../reviews`, `gh pr checks`, `gh run watch` and `gh release create`. Claude Code runs under your Windows user, so it picks up this login automatically.

### Agents approving PRs
GitHub doesn't let a PR's author approve their own PR or request changes on it. While everything runs under your account, reviewer agents post **comment** reviews, and *Approve / request changes* stays a **Me (manual)** step (the `gh: approve` capability is off). For real approvals later:
- **Second "bot" account** (GitHub allows one free machine account per person). Add it as a collaborator on your repos. In **GitHub...**, fill in **Reviewer account**, save its token, click **Log gh in with it**, then switch gh back to yourself with `gh auth switch --user <you>`. Tick **gh: approve**. Review steps then post and approve as that account through `GH_TOKEN="$(gh auth token --user <reviewer>)"`, which needs gh 2.40 or later.
- **GitHub App**: cleaner for a harness you build later, but more setup.

If you want branch protection to require a review, you need one of those two first. Otherwise you'd block your own merges.

## Ideas for later
- Connect the local board system (multi-tenant) as a second `Store` backend, or sync requests to it.
- An API harness that runs the team with `engine.build_prompt` and the Claude / OpenAI / local APIs directly.
- A "lessons learned" loop: when a session goes wrong, add a rule to `global_rules` or a step so every later prompt includes it.

## Development

Setup, build, test and lint commands and the project conventions are in [AGENTS.md](AGENTS.md).
In short: `pip install -r requirements-dev.txt`, then `python -m pytest` and `ruff check . && ruff format --check .`.

## License

MIT. See [LICENSE](LICENSE).
