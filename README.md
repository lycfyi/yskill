<div align="center">

# yskills

Agent Skills (plus one hook and one Claude Code mod) that I actually use, open-sourced one at a
time.

[![validate](https://github.com/lycfyi/yskills/actions/workflows/validate.yml/badge.svg)](https://github.com/lycfyi/yskills/actions/workflows/validate.yml)
[![plugin version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Flycfyi%2Fyskills%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=plugin&color=555)](.claude-plugin/plugin.json)
[![Agent Skills format](https://img.shields.io/badge/format-Agent%20Skills-555)](https://agentskills.io)
[![MIT license](https://img.shields.io/badge/license-MIT-555)](LICENSE)

[Install](#install) · [The skills](#the-skills) · [idle-return](#the-hook-idle-return) · [hud](#the-mod-hud) · [Contributing](#contributing)

<img src="docs/images/whats-next.png" width="867" alt="A Claude Code session after a three-hour break. The user types: back from lunch, where are we? The agent runs whats-next, checks git and the CI of PR #57, and answers first that the session can't be closed yet: PR #57 passed CI but isn't merged, so nothing is on staging. Three recap lines follow, then the next step as four clickable options; the first, recommended, is to merge, deploy to staging and test a slow upload.">

<sub>Back after three hours: the agent runs <code>whats-next</code> before it answers. A sample session.</sub>

</div>

Most of them solve the same problem from different angles: **you run many agent sessions in
parallel, you come back hours later, and every one of them greets you with a blank prompt** —
sitting in a worktree whose branch may have been merged, abandoned, or left far behind in the
meantime. `cold-read` solves another one: the agent that wrote the words can't see how a
first-time reader will misread them.

They follow the [Agent Skills](https://agentskills.io) open format, so they work in Claude
Code, Claude.ai, Codex, Cursor, OpenCode, Goose, and any other skills-compatible agent.

| Skill | Command | What it does |
| --- | --- | --- |
| [`whats-next`](skills/whats-next/SKILL.md) | `/whats-next` | Tells you whether the session can be closed, recaps it in 3–5 lines, then hands you the next step as clickable options |
| [`human-context-rebuild`](skills/human-context-rebuild/SKILL.md) | `/human-context-rebuild` | Pure recap, no decisions — a sub-30-second re-orientation in a fixed 5-field format |
| [`stale-check`](skills/stale-check/SKILL.md) | `/stale-check` | Says whether this branch/worktree is still worth working in — behind, merged (squash included), merged-then-kept-going, or about to conflict — and what would be lost if you dropped it |
| [`worktree-cleanup`](skills/worktree-cleanup/SKILL.md) | `/worktree-cleanup` | Removes the worktrees and branches stale-check found dead, only after proving each one is merged (squash included) and clean |
| [`cold-read`](skills/cold-read/SKILL.md) | `/cold-read` | Hands user-facing words (UI copy, landing pages, bios, decks, plans) to fresh-context readers who never saw the conversation, and returns numbered findings: text that shouldn't be on the page, and text that will be misread |

Also in this repo, for Claude Code only:

| Name | Kind | What it does |
| --- | --- | --- |
| [`idle-return`](#the-hook-idle-return) | hook | After you have been away for 3 hours, the agent runs `whats-next` before it answers your next message |
| [`hud`](mods/hud/README.md) | mod | A heads-up display above the prompt: context fill, repo state, turn progress with time estimates, and after you step away a recap plus an automatic `/whats-next` |
| [`session-sync`](mods/session-sync/README.md) | mod | Several sessions on one topic see each other's decisions at your next message; `/converge` lists where they disagree |
| [`vnc-agent-desktop`](docs/vnc-agent-desktop.md) | doc | How an agent drives a desktop app (WeChat) in its own Tart VM over VNC without taking your mouse: setup, MCP tool list, guards, operating notes to paste as a prompt |

**Which one do I want?** `human-context-rebuild` tells you where you are; `whats-next` tells
you where you are *and* hands you the next move as clickable options (plus a verdict on
whether the session can simply be closed). `stale-check` answers a narrower question about the
git side: is this branch still a valid place to work, and can the worktree go?
`worktree-cleanup` acts on that answer.

---

## Install

### Claude Code — plugin (recommended)

Installs every skill, keeps them updatable, and survives a machine rebuild.

```
/plugin marketplace add lycfyi/yskills
/plugin install yskills@yskills
```

**The plugin also turns on the [idle-return hook](#the-hook-idle-return):** when you come back
after 3 hours or more, the agent runs `whats-next` before it answers you. To turn it off, set
`IDLE_RETURN_THRESHOLD` to `0` in the `env` block of `~/.claude/settings.json`. The plain-file
install below leaves it off unless you pass `--idle-return`.

Or without entering the REPL:

```bash
claude plugin marketplace add lycfyi/yskills
claude plugin install yskills@yskills
```

Plugin skills are namespaced by the plugin, so invoke them as `/yskills:whats-next`,
`/yskills:human-context-rebuild`, `/yskills:stale-check`, `/yskills:worktree-cleanup` and
`/yskills:cold-read`. Claude also triggers them automatically when you say things like
"我们到哪一步了", "what should I do next" or "cold read this".

The HUD is a separate plugin in the same marketplace: `/plugin install hud@yskills`. See
[`mods/hud/README.md`](mods/hud/README.md).

Update later with `/plugin marketplace update yskills` then `/plugin update yskills`.

### Other ways to install

<details>
<summary><b>Claude Code — plain files, no plugin</b></summary>

If you'd rather not use plugins, drop the skill folders in and get the shorter
`/whats-next` command:

```bash
curl -fsSL https://raw.githubusercontent.com/lycfyi/yskills/main/install.sh | bash
```

That clones to a temp dir and copies every skill into `~/.claude/skills/`. From a clone:

```bash
git clone https://github.com/lycfyi/yskills.git && cd yskills
./install.sh                      # every skill -> ~/.claude/skills/
./install.sh whats-next           # just one
./install.sh --link               # symlink instead of copy, so edits track the repo
./install.sh --idle-return        # also add the idle-return hook (needs jq)
```

Or by hand — a skill is just a folder with a `SKILL.md`:

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

</details>

<details>
<summary><b>Codex</b></summary>

Codex reads skills from `~/.agents/skills` (user level) and `.agents/skills` (repo level):

```bash
curl -fsSL https://raw.githubusercontent.com/lycfyi/yskills/main/install.sh | bash -s -- --agent codex
```

From a clone, `./install.sh --agent codex`, or manually:

```bash
mkdir -p ~/.agents/skills
cp -r skills/* ~/.agents/skills/
```

Restart Codex so it picks up the new skill metadata.

</details>

<details>
<summary><b>Claude.ai, Claude Desktop, Cowork, and cloud sessions</b></summary>

These don't read `~/.claude/skills` on your machine — you upload the skill to your account
instead. Build the zips:

```bash
scripts/package.sh
# dist/cold-read.zip
# dist/human-context-rebuild.zip
# dist/stale-check.zip
# dist/whats-next.zip
# dist/worktree-cleanup.zip
```

Then upload each `.zip` under **Settings → Capabilities → Skills** on
[claude.ai](https://claude.ai) (or **Customize** in the Claude Desktop sidebar). Skills
enabled on your account are what Cowork and scheduled cloud sessions load at session start.

All skills stick to the six spec-allowed frontmatter fields, so they upload without the
`Unexpected key(s) in SKILL.md frontmatter` error that Claude Code-only fields cause.

</details>

<details>
<summary><b>Cursor, OpenCode, Goose, and other agents</b></summary>

```bash
./install.sh --agent cursor        # ~/.cursor/skills
./install.sh --agent opencode      # ~/.config/opencode/skills
./install.sh --agent goose         # ~/.config/goose/skills
./install.sh --agent all           # every agent already present on this machine
./install.sh --dir /some/other/skills-dir
```

For anything not in that list, check where your agent looks for skills and point `--dir` at
it. The skill folders themselves are portable and need no changes.

</details>

<details>
<summary><b>Project-scoped install</b></summary>

To make the skills available to everyone working in one repo (and to Claude Code cloud
sessions, which load skills committed to the cloned repository):

```bash
./install.sh --agent claude-project   # ./.claude/skills
./install.sh --agent codex-project    # ./.agents/skills
```

Then commit the result.

</details>

<details>
<summary><b>Uninstall</b></summary>

```bash
cd ~/.claude/skills && rm -rf whats-next human-context-rebuild stale-check worktree-cleanup cold-read
# idle-return, if you installed it with --idle-return: delete the folder, then remove the three
# entries that point at it from "hooks" in ~/.claude/settings.json
rm -rf ~/.claude/hooks/idle-return
# or, if installed as a plugin:
claude plugin uninstall yskills@yskills
claude plugin marketplace remove yskills
```

</details>

---

## The skills

### `whats-next`

You run many sessions in parallel. You come back after half a day and can't remember where
any of them stands — and every session greets you with a blank prompt.

Type `/whats-next` and the session re-orients you instead:

1. **First line, always: can this session be closed right now?** ("✅ safe to close — nothing
   running, everything on disk" / "⚠️ not yet — X is still running / Y only exists in this
   conversation"). If it's not closable, it names the single cheapest action that would make
   it closable.
2. A 3–5 line recap of what the session is about and where it stopped.
3. The next step as clickable choices (Yes/No, A/B/C/D) — concrete actions like "deploy to
   staging and run acceptance", never "continue the work". Pick one and it executes
   immediately. No blank prompt to fill in.

Rules baked into the prompt: only trust actual tool-call records (a step that was described
but never executed didn't happen); never fabricate results for anything still running; never
re-ask a decision that was already made.

It also works in a **fresh context with zero history**: point it at a worktree or branch
(`/whats-next` in a new session, or "这个 worktree 做到哪了") and it rebuilds the state from
git evidence instead — uncommitted diffs, branch commits vs. base, handoff/task docs — and
the verdict becomes "can this worktree be wrapped up (merged/PR'd/deleted)?"

### `human-context-rebuild`

The companion skill: a pure recap, no decisions. Type `/human-context-rebuild` (or just say
"remind me what we're doing" / "我们到哪一步了") and get a sub-30-second re-orientation:

```
**现在在做 / Now**: …
**为什么 / Why**: …
**目标 / Goal**: …
**进展 / Done**: …
**下一步 / Next**: …
```

Under 150 words, anchored on file paths, branch names, and confirmed decisions — the things
your brain latches onto faster than prose. Bilingual by design: it matches whatever language
the session is running in.

### `stale-check`

You open a worktree you haven't touched in a week. Is the branch still worth working on? Was it
merged already? Did you commit something after the PR landed? `/stale-check` (or "is this branch
stale?", "这个 worktree 还能用吗", "哪些 worktree 该清了") runs a read-only git probe and answers in
one screen:

```
【LEFTOVER — merged, then kept going】feat/export-csv vs main: PR #2 merged a month ago, then
1 more commit landed on the branch and was never pushed.

- Main has nothing new besides the PR's own merge commit.
- Would be lost: 5f18a0d "feat(export): never report a partial export as complete" — only on
  this machine.
- Next: don't delete yet. Move 5f18a0d to a fresh branch off main and open a PR (rebase is clean).
```

The verdicts: **LEFTOVER** (PR merged, commits after it), **DEAD** (merged — fast-forward, rebase,
or squash — or PR closed), **REUSED** (merged branch with new uncommitted work on top),
**CONFLICTING** (behind, and a rebase would conflict), **STALE** (clearly behind), **DRIFTING** (a little
behind), **FRESH**. Each report also names what would be lost:
unpushed and post-merge commits, dirty and untracked files. `--all-worktrees` sweeps every
worktree of the repo and marks the ones that can go.

Under the verdict it says what the branch was for (PR title, first commit, the folders it
touched), because that is the next question people ask. It never rebases, merges, or deletes
branches or files; the only side effect is `git fetch --prune`, which refreshes the remote-tracking
refs. It
detects squash merges from git alone (a multi-commit branch's combined diff matched against target),
and uses `gh` when available for PR state and post-merge commits. The target branch defaults to
`origin/HEAD`; override it with `--target develop` or `STALE_CHECK_TARGET`.

Six worked examples from real runs, names changed, are in
[`skills/stale-check/references/examples.md`](skills/stale-check/references/examples.md).

### `worktree-cleanup`

The second half of `stale-check`. Say "clean up my worktrees" or "delete the merged ones" and it
removes only what it can prove is merged and clean: fast-forward, rebase or squash merges (a
merged PR whose head is exactly the branch tip), with no uncommitted files and no stash made on
the branch. It stops dev servers still running inside first, because a running dev server
recreates the folder right after you delete it. Everything else goes on a "needs your call"
list with the one fact you need to decide. It uses plain `git worktree remove` and
`git branch -d/-D`; if an IDE or agent app made the worktree, it uses that tool's own delete
command instead.

### `cold-read`

The agent that wrote a change read the requirements, the discussion and the design rationale, so
every sentence it wrote looks obvious to it. `/cold-read` (or "冷读一下", "would a new user get
this?") hands the words to readers that never saw any of that:

- a **rubric reviewer** on the strongest model, with a two-pass rubric: first, sentences that
  shouldn't be on the page at all (implementation talk, design rationale, restated requirements,
  promises, placeholders); then a lazy-read test (what does someone who reads only the first line
  and the buttons believe?) and eight signals such as unclear subjects, buttons that hide the
  consequence, raw codes, undefined groups and numbers without a unit;
- **persona readers** for pages that must sell or persuade — a busy owner, a skeptical buyer, a
  CTO, three kinds of investor — each reporting what they understood and what they would do.

It returns one numbered list, so you can answer "1 fix, 2 skip, 3 your call". Each reader is one
subagent; on the 27-item exam, one rubric review used about 130k tokens.

<p align="center">
  <img src="docs/images/cold-read.png" width="921" alt="Left: a 'Skip next week?' sheet from a made-up recipe-box app, with three phrases underlined and numbered: 'Tier 2 members get 4 skips per quarter.', 'Changes after the cutoff are processed in the next cycle.' and the 'Continue' button. Right: the cold-read hand-over in Claude Code. Two readers who never saw the chat found three problems; each comes with the quoted text, a rewrite and what the readers thought, for example that 'Continue' kept the box coming. It ends with: reply by number, 1 fix, 2 fix, 3 your call.">
  <br>
  <sub>A screen from a made-up recipe-box app, and what two cold readers made of it.</sub>
</p>

It ships with a calibration exam: two answer-keyed sets of copy. Set A was used to tune the
rubric; set B is held out and only checks it. With the current rubric, one run caught 20 of 21
problems in set A and 12 of 13 in set B, with no false alarms
([details](skills/cold-read/exam/README.md)).

### The hook: idle-return

Claude Code has no idle event, so [`hooks/idle-return.sh`](hooks/idle-return.sh) is three hooks:
`Stop` records when the agent finished, `UserPromptSubmit` and `SessionStart` (on resume) compare
against it. After a gap of 3 hours or more, it adds a note for the agent: run `whats-next` first,
then answer, unless the message is itself a clear new task. If `whats-next` already ran and you
haven't typed since, it stays quiet.

It comes with the plugin. Without the plugin, `./install.sh --idle-return` copies it to
`~/.claude/hooks/idle-return/` and adds the three entries to `~/.claude/settings.json`, after a
backup. Settings, in the `env` block or your shell:

| Variable | Default | |
| --- | --- | --- |
| `IDLE_RETURN_THRESHOLD` | `10800` | Seconds away before it fires; `0` turns it off |
| `IDLE_RETURN_LANG` | `en` | `zh` writes the note in Chinese |
| `IDLE_RETURN_STATE_DIR` | `~/.claude/state/idle-return` | One timestamp file per session. Ones older than 30 days are deleted; other files in the folder are left alone |

It needs `jq`; without it, the hook does nothing.

### The mod: hud

A Claude Code mod that draws a few rows above the prompt: how full the context is, the state of
your repos, the current step with a time estimate, and, after you step away, a three-line recap
and an automatic `/whats-next`. Install it with `/plugin install hud@yskills`. Rows, settings
and costs are in [`mods/hud/README.md`](mods/hud/README.md).

<p align="center">
  <img src="docs/images/hud.png" width="867" alt="The HUD in two terminal windows. While it works: a context row with a bar of ten cells at 45 percent, tokens, cost and usage limits; a repo row with the branch, 2 commits ahead and 3 files changed by this session; a task row with the current step, 3 of 5 step cells filled and an estimate of 12 minutes, done at 12:52. When you come back: the same context and repo rows, then a three-line recap. Goal and Last are in cyan; the Next line has a yellow label and says: Don't close, CI is still running on PR #57.">
  <br>
  <sub>The HUD while the agent works, and when you come back. A sample session.</sub>
</p>

---

## Repo layout

```
yskills/
├── skills/                        # the skills themselves — portable, copy anywhere
│   ├── whats-next/SKILL.md
│   ├── human-context-rebuild/SKILL.md
│   ├── stale-check/
│   │   ├── SKILL.md
│   │   ├── scripts/stale_check.sh    # the read-only git probe
│   │   └── references/examples.md    # worked examples, names changed
│   ├── worktree-cleanup/SKILL.md
│   └── cold-read/
│       ├── SKILL.md
│       ├── references/               # rubric.md, personas.md
│       └── exam/                     # two answer-keyed sets and score.py
├── hooks/
│   ├── hooks.json                 # idle-return, loaded with the plugin
│   └── idle-return.sh
├── mods/hud/                      # the HUD, a separate plugin in the same marketplace
├── .claude-plugin/
│   ├── plugin.json                # Claude Code plugin manifest
│   └── marketplace.json           # marketplace catalog (this repo is its own marketplace)
├── docs/vnc-agent-desktop.md      # write-up: an agent's own Mac via Tart + VNC
├── docs/images/                   # the README figures; src/ has the HTML they are drawn from
├── install.sh                     # cross-agent installer
└── scripts/
    ├── validate.py                # Agent Skills spec validation
    ├── test-idle-return.sh        # checks for the idle-return hook
    ├── package.sh                 # build dist/*.zip for claude.ai upload
    └── render-figures.sh          # redraw docs/images/*.png from docs/images/src/
```

## Contributing

Add a skill as `skills/<name>/SKILL.md`, with frontmatter limited to the six fields the
[spec](https://agentskills.io/specification) allows — `name`, `description`, `license`,
`compatibility`, `metadata`, `allowed-tools`. `name` must match the directory name, and
`description` must say both what the skill does *and* when it should trigger, in under 1024
characters. Anything beyond those fields is Claude Code-only and breaks claude.ai upload.

Then check it:

```bash
pip install pyyaml
python3 scripts/validate.py      # spec compliance
claude plugin validate .         # plugin + marketplace manifests
scripts/test-idle-return.sh      # the idle-return hook
claude plugin validate mods/hud && claude plugin test mods/hud   # the HUD
claude plugin validate mods/session-sync && claude plugin test mods/session-sync
```

CI runs the spec validation, the hook checks, shellcheck and packaging on every push and pull
request, plus a security workflow: gitleaks over the full history, zizmor on the workflows, and
CodeQL on the TypeScript, Python and Actions code. `main` only takes pull requests, and all of
these checks must pass first. See [SECURITY.md](SECURITY.md).

If a change alters what a skill prints or how the HUD looks, update its figure in
`docs/images/src/` and run `scripts/render-figures.sh` (needs Google Chrome and ImageMagick).

## License

MIT
