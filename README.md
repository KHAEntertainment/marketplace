[![Marketplace](https://ascii.rest/banner/Marketplace.svg?color=d62e58,f84420&font=tall&shadow=heavy&size=l)](https://ascii.rest/banner/)

Claude Code plugins from KHA Entertainment. Add the marketplace once, then install only the plugins you want.

> [!TIP]
> **Keep your coding harnesses up to date with [OFA — One For All](https://github.com/KHAEntertainment/ofa).**
> Detect installed harnesses such as Claude Code and Codex, check for updates, and choose what to update from one terminal picker.
> OFA is a standalone CLI, installed separately from these plugins: `brew install KHAEntertainment/tap/ofa` or `npm install -g @khaentertainment/ofa`.

## 1. Add the marketplace (once)

In your terminal:

```sh
claude plugin marketplace add KHAEntertainment/marketplace
```

Or inside a Claude Code session:

```
/plugin marketplace add KHAEntertainment/marketplace
```

## 2. Pick your plugins

Click a plugin to see what it does and how to install it. Each one installs on its own.

The commands use the terminal form. Inside a session, type `/plugin install ...` instead of `claude plugin install ...`.

### Running agents

<details>
<summary><b>handoff</b>: saves a resume note before your context compacts</summary>

<br>

Before your context is compacted, the agent writes itself a resume note. The session compacts, then the agent reads the note and carries on where it left off.

```sh
claude plugin install handoff@kha-marketplace
```

After install: nothing to run. It triggers at 80% context (configurable) or when you type `/compact`; `/compact now` compacts at once without a note. Needs a Claude Code build with module hooks.

Also on Codex or OpenCode? `npx @khaentertainment/handoff` installs it for every harness on the machine. It keeps an existing `handoff@kha-marketplace` install for Claude Code, so you never end up with two. On Codex, approve the plugin's 5 hooks in Codex's `/hooks` screen afterwards: Codex runs none of them until then.

</details>

<details>
<summary><b>view-limits</b>: checks your coding-plan credits and rate limits before you dispatch sub-agents</summary>

<br>

Checks the credit and rate-limit status of your coding-plan accounts (MiniMax, Kimi, GLM, DeepSeek, OpenRouter, Xiaomi as an experimental opt-in, or your own OpenAI- or Anthropic-compatible route) before you send work to sub-agents. An optional background daemon keeps that status fresh and serves a read-only dashboard page on your Mac, plus an opt-in, read-only view for your phone over your local network or Tailscale, with account and host details removed.

```sh
claude plugin install view-limits@kha-marketplace
```

After install: run `/view-limits:setup` to add your keys (it also installs the small package that draws the coloured view banner), then `/view-limits` for a live view. Codex and OpenCode run the same `vl.js view` command. To keep the status fresh in the background, run `/view-limits:dashboard`: it starts the dashboard daemon if it isn't running and opens the page in your browser. `/view-limits:dashboard-stop` shuts the daemon down and `/view-limits:dashboard-status` reports what it last collected. Codex gets the same three as the `view-limits-dashboard`, `view-limits-dashboard-stop` and `view-limits-dashboard-status` skills, and OpenCode as `/dashboard`, `/dashboard-stop` and `/dashboard-status`. `vl.js dashboard lan enable --interface <ip>` turns on the phone view. It takes effect at the next daemon start, so if the dashboard is already running, run `/view-limits:dashboard-stop` and then `/view-limits:dashboard`. Kimi routes now use the global host `api.kimi.ai` by default; China Kimi accounts set `"region": "china"` on the route's `monitor` (GLM China accounts can do the same). If a Kimi or GLM route's region or endpoint is set wrong, the dashboard page says what's wrong and how to fix it. Dashboard rows show each built-in provider's logo, bundled with the plugin, so nothing is fetched; custom providers get a generic icon. The plugin's README is now a short landing page, with the full reference in its `docs/` folder. With no routes configured yet, `/view-limits` now shows an empty view when the harness read fails, including a timeout, and credential notices from `vl.js report` and `vl.js status`, plus the session-start message, show control characters in route names as visible escapes. Xiaomi has its own setup command, `/view-limits:setup-xiaomi`, because it reads Xiaomi's console through your Chrome session rather than a stored key. The dashboard page has a System / Light / Dark theme switch, keeps cards in a row the same height, says why a card has no reading, and shows "<1% left" for a remainder too small to round. Starting the dashboard before anything is set up now says so, instead of asking you to retry. Slash commands and the plugin's hooks now use the same data folder, the plugin's own, and settings already in `~/.view-limits` are copied into it once; if that copy cannot finish, the commands say why. Codex and OpenCode share that folder when you set `VIEW_LIMITS_DATA_DIR` to it.

</details>

<details>
<summary><b>dev</b>: guides work from issue to pull request, writes READMEs, and coordinates milestones</summary>

<br>

Showrunner turns Claude Code into a Tech Lead that clarifies requirements, delegates work in separate worktrees, and coordinates QA, review, and a retrospective. It also includes a skill for writing and updating READMEs and the Showrunner multi-milestone coordinator (Traycer 2.0).

```sh
claude plugin install dev@kha-marketplace
```

After install: restart Claude Code. Run `/dev` to start, `/dev plan` to plan only, `/dev:readme-authoring` to work on a README, or `/dev:showrunner` (alias `/showrunner`) for multi-milestone coordination under Traycer 2.0. On older Claude Code versions or alongside a manual install, use `/dev:dev` for the plugin.

> **Upgrading from `dev-skill` (before 2.2.0)?** Follow the [migration guide](https://github.com/KHAEntertainment/showrunner/blob/main/docs/install.md#migrate-to-the-dev-suite) to install `dev@kha-marketplace` with the same scope and enabled state, then uninstall `dev-skill@kha-marketplace` to avoid duplicate `/dev` commands.

</details>

<details>
<summary><b>project-resync</b>: rebuilds a project's context when the docs, tracker and code stop agreeing</summary>

<br>

Compares the code against the docs, plans, issue tracker, memory and git history, and reports where they disagree, with the evidence for each finding. Works with whatever tracker and memory tools you have. It's read-only: tests and installs only run if you say yes.

```sh
claude plugin install project-resync@kha-marketplace
```

After install: nothing to run. The skill loads when you ask to resync, or when a handoff or plan clearly disagrees with the repo; `/project-resync:project-resync` runs it directly. Also available for other harnesses via `npx skills add KHAEntertainment/project-resync` (tested on Claude Code and Codex).

</details>

### Building with Claude

<details>
<summary><b>authoring-kit</b>: builds skills, hooks, subagents and plugins from the live Claude Code docs</summary>

<br>

Has Claude build Claude Code skills, hooks, subagents and plugins from the live code.claude.com docs instead of stale training data.

```sh
claude plugin install authoring-kit@kha-marketplace
```

After install: the `claude-code-authoring` skill loads when you ask Claude to build one of those. Previously listed as `claude-code-dev-kit`, which could not install; use `authoring-kit`.

</details>

<details>
<summary><b>self-updating-skills</b>: builds and maintains self-updating Agent Skills and harness extensions against live docs</summary>

<br>

Bundles four self-updating skills (`self-updating-skills`, `claude-code-authoring`, `codex-authoring`, and `opencode-authoring`) powered by a single-file `upkeep.sh` runtime (`check`, `fetch`, `stamp`, `sync`) that verifies upstream package/tag pins, reference `Verified` dates, live `.md`/`.mdx` documentation, and SHA-256 frozen owner-policy blocks.

```sh
claude plugin install self-updating-skills@kha-marketplace
```

After install: the matching skill loads when you create/retrofit a self-updating skill or author extensions for Claude Code, OpenAI Codex CLI, or OpenCode. Also installable across all Agent Skills harnesses via `npx skills add KHAEntertainment/self-updating-skills`.

</details>

<details>
<summary><b>jev</b>: guides adding TypeSafe's Jev decision model to a project</summary>

<br>

Helps you decide when and how to add TypeSafe's Jev decision model to a project: which access path (TypeSafe, OpenRouter, Vercel AI SDK/Gateway, Cloudflare), which framework, which harness pattern (tool-call gates, routers, triage), and how to calibrate and run it. Pairs with TypeSafe's official `typesafe-ai/skills`.

```sh
claude plugin install jev@kha-marketplace
```

After install: ask Claude about integrating Jev and the `jev-integration` skill takes over.

</details>

<details>
<summary><b>npm-publish</b>: keeps agents on npm's current token-free publishing workflow</summary>

<br>

Redirects agents from deprecated `npm token create` and `NPM_TOKEN` secrets to npm's current publishing methodology: OIDC trusted publishing (`id-token: write`), staged publishing (`npm stage publish` with 2FA approval), and automatic provenance.

```sh
claude plugin install npm-publish@kha-marketplace
```

After install: the `npm-publish` skill loads automatically whenever publishing to npm is in scope. Also available for Codex, OpenCode, and other harnesses via `npx skills add KHAEntertainment/npm-publish`.

</details>

### Secrets

<details>
<summary><b>enigma</b>: lets the agent use API keys without seeing them</summary>

<br>

You enter the secret through a one-time local URL; the value is not returned in MCP tool responses. `enigma_reveal` shows it to you directly, and `enigma run` injects it into a child process's environment.

```sh
claude plugin install enigma@kha-marketplace
```

After install: ask the agent to add a key, for example "I need to add my OpenAI API key for this project."

> **Heads up:** child-process output can still expose a secret (for example `enigma run -- printenv NAME`).

> **Upgrading from before 0.3.0?** Secrets saved from a worktree, symlinked clone path, or submodule need `enigma migrate-scope`.

</details>

---

## For maintainers

### Where versions live

`.claude-plugin/marketplace.json` is the source of truth. Each entry's `source.ref` pins the plugin to a release tag, so an install resolves to a known version and does not silently drift. This README deliberately lists no current or pinned versions. The only versions it names are in upgrade notes, such as enigma's "Upgrading from before 0.3.0?".

Cutting a release in a source repo does **not** reach users on its own: bump that entry's `source.ref` in `.claude-plugin/marketplace.json` and merge.

### Updating a plugin

Every pin bump also brings that plugin's entry in this README up to date, in the same PR:

1. Bump the entry's `source.ref` in `.claude-plugin/marketplace.json`.
2. Read the source repo's README at the new tag. Check the plugin's entry above against it: the summary line, what it does, the install command, and the "After install" line. Change whatever the release changed.
3. Keep the format: one collapsed `<details>` entry per plugin, under its category, with a one-line summary, an install command, and an "After install" line. No current or pinned versions. An upgrade note may name the version a migration starts from.

Adding a plugin means a new entry in the same format, under the category that fits. Removing one means removing its entry.

Two entries have sources worth knowing about:

- `dev` builds from the `KHAEntertainment/showrunner` repo.
- `enigma` lives at `plugins/enigma/` in `Clarit-AI/enigma` (git-subdir source type).

### CI guards this

[`verify-catalog`](.github/workflows/verify-catalog.yml) resolves every entry on each PR and weekly, cloning **anonymously** the way a real user does. It fails when:

- `source.ref` does not exist, or the source repo is not publicly readable
- the plugin name at that ref no longer matches the catalog entry name
- an entry declares a `version` that differs from the ref's manifest
- a plugin name uses a prefix Anthropic reserves (`claude-`, `anthropic-`, …)

`claude plugin validate` does **not** cover these. It checks manifest shape only, so a dead pin passes validation and fails at install time. Unpinned entries are reported as warnings rather than failures; pinning is a deliberate per-plugin choice.

### Repository rename

This repository was renamed from `KHAEntertainment/kha-marketplace` to `KHAEntertainment/marketplace`. The manifest's `name` remains `kha-marketplace`, so install identifiers such as `view-limits@kha-marketplace` stay as they are.

GitHub redirects clone, fetch, and push from the old URL, but the redirect does not rewrite local Git configuration. Update existing clones:

```sh
git remote set-url origin https://github.com/KHAEntertainment/marketplace.git
git remote -v
```

If your publishing remote has another name, replace `origin`. Use the new URL in publishing scripts and contributor instructions.

**Do not recreate a repository at the old path:** doing so would remove the redirect. See [GitHub's repository rename documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository).
