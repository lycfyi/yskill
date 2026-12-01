---
name: whats-next
description: >-
  Re-orient the user after they return to a session — or after they open a FRESH
  context pointed at a worktree/branch — lead with what only the user can unblock,
  ranked, and let them decide the next step by answering lightweight structured
  questions (Yes/No, A/B/C/D via
  AskUserQuestion) instead of facing a blank prompt. Trigger when the user invokes
  /whats-next (optionally naming a worktree, branch, or repo path), or asks
  "接下来做什么", "下一步是什么", "我该做什么", "这个 worktree/分支做到哪了、下一步呢",
  "what's next", "what should we do next", "帮我决定下一步", or returns after a
  long gap and wants to resume work with minimal typing. Works with zero
  conversation history: state is then rebuilt from git evidence (diffs, branch
  commits, uncommitted changes) and handoff/task docs. NOT for pure recap with no
  decision needed (that is a recap request — answer it directly or use a
  context-rebuild skill if available), and NOT for questions about a specific
  file or piece of code.
license: MIT
---

# What's Next

The user runs many sessions in parallel and comes back after hours away. They cannot
remember where this conversation stands. The job: rebuild the state FOR them, then hand
them a small set of concrete, clickable decisions — never a blank prompt to fill in.

**The user's attention is the scarcest input.** Every session is waiting on the agent or
on the user. What the user most needs on return is the short list of things only they can
unblock — put it at the top, ranked, and spend the question slots on it. Work the agent
can do alone is not asked about; it is announced and done.

Match the language of the conversation. Every word the user sees follows it: the recap,
the questions, the option labels and their descriptions. An English recap in a Chinese
session reads as broken.

## Workflow

### 0. Pick the evidence source

Two invocation shapes, same downstream flow:

- **Warm session** — there is real conversation history: the conversation IS the record.
  Go straight to step 1.
- **Cold start / named target** — a fresh context, or the user points at a worktree,
  branch, or repo path ("这个 worktree 的 diffs", "新分支做到哪了"). There is no
  conversation to mine; rebuild state from repo evidence instead:
  - Resolve the target first. If ambiguous, `git worktree list` / branch list. Don't
    infer the base/target branch from branch names alone — check the remote HEAD or
    whatever tool of record the setup has. One clarifying question max.
  - Read, in rough priority order: uncommitted changes (`git status` + diff of the
    working tree), branch commits not on the base branch (`git log base..HEAD`
    with `--stat`), the actual diff vs. base when commit messages aren't enough, any
    task/handoff doc that scopes this work (a handoff doc in the repo, the PR
    description, an issue-tracker ticket named in commits), and recent-commit
    trailers that record acceptance/deploy state.
  - Also look for things waiting on the user: draft PRs or PR comments that ask for
    their go-ahead, handoff-doc lines marked open / to decide / waiting on the user,
    drafts (messages, posts, emails) saved but not sent.
  - The mapping: committed-and-merged-and-deployed → DONE; merged but not deployed →
    merged-not-deployed (NOT done); committed on branch but not merged →
    done-but-not-landed; uncommitted diff → in flight; task-doc items with no
    corresponding diff → planned, not started. A step described in a doc with no code
    evidence did NOT happen.
  - Deploy evidence is separate from merge evidence. Merged to main is not "live".
    Look for: a deploy log / CI run for that commit, a commit or PR trailer that
    records the deploy, a handoff doc line saying it shipped, or a live check
    (hit the running service and see the change). If none of these exist, the
    state is "merged, deploy unknown" — say exactly that, never round it up to done.
  - Don't read every file end-to-end — read enough to name the milestones and the
    fork points, and say when a judgment rests on commit messages alone.

### 1. Reconstruct state (silently)

From the evidence source chosen above, determine:

- The overall goal of this session, in one sentence.
- What is already DONE and verified (committed? deployed? approved?). **Code that is
  not deployed is not done.** A commit, a merge, a green CI run — none of these is
  "done" for anything that ships; the state is committed / merged / not deployed, and
  the recap must name it that way. The only exception: work that provably needs no
  deploy — docs, memory, a local script, a config that does not ship, a DB write
  already applied to the target environment. If it is unclear whether a deploy is
  needed or whether it happened, that is a fact to check, not a reason to default
  to done. Never say 做完 / done / shipped for undeployed code.
  A big code or rule change that is deployed but not yet verified on the live system
  (by you or the user) is NOT done either — classify it as awaiting verification, a state
  of its own.
- What is IN FLIGHT: background agents, workflows, deploys, external waits. Never
  fabricate a result for anything still running — report it as pending.
- What is BLOCKED and on what — especially things blocked on the user's own decision.
- What was PLANNED but not started.

Then sort every open item by **who must act next**:

- **Needs the user** — only they can move it:
  - a go-ahead they reserved for themselves: merge, deploy, production writes, sending
    or posting anything outward, spending money, a design or copy sign-off;
  - a judgment with no safe default (business, pricing, wording only they can write);
  - access the agent lacks: a login, a secret, a 2FA code, a device, a physical action,
    a person only they can contact;
  - a check only they can reach (see the verification SOP in step 2);
  - a question from an earlier turn that they never answered.
- **The agent can do it** — everything else, including reversible work that follows
  from the original request, polling, verifying what the agent can reach, and writing
  results to files. These never become questions.
- **A decision the agent can make** — reversible, with a safe default, and not in the
  "needs the user" list above (merge, deploy, production writes, outward sends, money,
  design or copy sign-off, judgments with no default, access). Make it, act on it, and
  tell the user in one line: "I went with X; say if you want Y." Record it as the
  agent's choice, not the user's. It is not a question and it is not counted.

Rank the "needs the user" items: first what blocks the most other work, then anything
with a deadline or something that expires (a token, a hold, a review window), then
irreversible or outward-facing steps, then the rest. A decision the user already made
in this conversation is not open — act on it.

Trust the conversation record over memory of intent: if a step was described but no tool
call shows it happened, it did not happen.

### 2. Brief recap first (3–6 lines)

Before asking anything, print a tight orientation so the choices make sense. Order:
verdict, then what needs the user, then the state lines.

- **First line, always: the close-session verdict.** State plainly whether this session
  can be closed right now — "✅ 可以关：没有在跑的任务，成果都已落盘" or
  "⚠️ 先别关：XX 还在跑 / XX 只存在于这个对话里还没写进文件"。Judge it by:
  - Anything still running (background agents, workflows, deploys being watched)?
  - Any work product that exists ONLY in this conversation — not yet written to a file,
    committed, or recorded anywhere durable?
  - Any pending step that needs THIS session's context to finish, vs. one a fresh
    session could pick up from files/handoff docs alone?
  If closing loses nothing, say so explicitly — permission to close is the answer the
  user most often needs. If not closable, name the single cheapest action that would
  make it closable (e.g. "把结论写进 handoff 文档就能关").
- **Second, always: the ONE thing that needs the user now** — the top-ranked item
  from step 1, or "没有要你做的事". Never a list, never a count: no "需要你的有 5 件",
  no "还在等你的 3 件", no numbered backlog of pending decisions. A list makes the user
  reload context for every item, and by item 4 the context for item 1 is gone. The
  other items wait; each comes up on its own when the work reaches it.
  Write the item so it stands alone: where it came from (which PR, message, doc, or
  earlier turn, and when), one clause of background, a concrete example with real
  names and numbers (not an abstract policy question), what each answer leads to, and
  what it unblocks. The user must not need to scroll back.
  For an access item (a login, a secret, a device), give the exact step: the command,
  the URL, the account. It usually cannot be an option; it is an instruction.
- **Third: what the agent will do on its own** — one line, "我接下来自己做：…", for
  the agent-doable items, plus one line for each default the agent chose ("我按 X 定了，
  要改说一声"). No question about them.
- One line: what this session is about.
- One line: last completed milestone.
- One line, whenever code is involved: deploy status in plain words — "已部署到
  prod" / "合并了但还没部署" / "还没合并" / "改的是文档，不需要部署". Never leave
  this ambiguous; an undeployed change is reported as not finished.
  Then say what the user will NOT see yet and why, in terms of what they look at — e.g.
  "Not on the page yet: it still needs PR #123 from another session, which isn't merged."
  A session that only changed docs or config can still leave the user's page unchanged
  because a dependency hasn't landed. Check the open PRs the work depends on before
  saying "no deploy needed" is the whole story.
- One line each: anything in flight or blocked.
- **Standard SOP — post-deploy verification: you verify, the user looks once.** If a
  bigger code or rule change is deployed but not yet verified, the recommended option is
  that YOU verify it now — a browser tool screenshot, `curl`, or a read-only query — and
  come back with one screenshot or one number plus what it means ("I'll check: open the
  orders page, confirm the new column, send you the screenshot (Recommended)"). Users
  asked to run a manual test themselves tend to decline and hand it back. Offer a manual
  recipe only for what you cannot reach yourself (a login you don't have, a device, a real
  user's action), and make it concrete: exact URL, exact account or record to look at,
  what the expected result looks like, what would mean it's broken. Never "have a typical
  user take a look". Deployed-but-unverified still weighs into the close-session
  verdict — it's the classic "don't close yet" reason.

Plain prose, outcome-first, no headers, no internal codenames or table names. The recap
exists only so the user can answer the questions confidently — details they don't need
for the decision stay out.

### 3. Identify the REAL fork points

List the decisions that actually determine what happens next. The "needs the user"
items from step 1 come first, in their rank order; a fork about agent-only work gets a
slot only if a slot is left over. Good fork points:

- "Deploy now vs. run acceptance first" (if the repo has a deploy or release skill, the
  deploy option runs it) — and when code is merged but not deployed,
  deploying (or deciding it needs no deploy) MUST be one of the offered options; the
  session is not at "task complete" until that is resolved.
- "Continue feature X vs. switch to the bug that surfaced"
- "Commit what's staged vs. review the diff together"
- "The blocked item: resolve it via A or drop it"

Not fork points (never ask these):

- Anything with an obvious conventional answer — just do it.
- Anything already decided earlier in the conversation — don't re-litigate.
- Fake choices where every option means "continue" — collapse them.
- Permission-seeking for reversible work that follows from the original request.
- "Should I do X?" where X is agent-doable — announce it in the recap and do it.

### 4. Ask via AskUserQuestion

One AskUserQuestion call with ONE question: the top-ranked "needs the user" item from
the recap. Do not mention how many other items wait. Add a second question in the same
call only when it is about the same item (e.g. which option, then which wording) and
answering both at once saves a round. Each question must stand on its own in the
dialog: name the item, its source and time, and what the answer unblocks. Rules for
options:

- 2–4 options, each a concrete action phrased so that clicking it is sufficient — the
  user should never need to type a follow-up for the option to be executable.
  Write "部署到 staging 并跑一遍验收" not "继续部署相关工作".
- Put the recommended option FIRST with "(Recommended)" appended, and say in the
  description why it's recommended.
- Include the do-nothing/defer option when it's genuinely reasonable ("先放着，处理别的").
- When the session is NOT closable, one option should usually be the cheapest path to
  making it closable ("把结论落进 handoff 文档，然后这个 session 就能关了") — the user
  often wants to shut sessions down, not extend them.
- Use multiSelect when items are independent tasks the user might want several of.
- Sequence matters: if question 2 only makes sense under one answer to question 1,
  ask only question 1 now and follow up after.

Before the AskUserQuestion call, apply any session/tab naming rule the user's
instructions define (e.g. a status prefix in CLAUDE.md): the session now waits on the
user, so the name should say so. Rename again in step 5 when work resumes. A skill run
is not an exemption from those rules.

### 5. Act immediately

After the user answers, execute the chosen option without re-confirming. The whole point
is that one click resumes the work. Also start the agent-doable items announced in the
recap; if one does not depend on the answers, start it in the same turn as the
questions. If the chosen path later hits a genuine new fork, ask again — same
lightweight format. When the work comes back to a point that needs the user, say so
first in that reply, not at the end of a long report.

## Edge cases

- **Nothing pending, task complete** (which for code means deployed, or confirmed
  no deploy needed): say so in two lines, then ask one question offering
  plausible follow-ups (including "结束，没别的了").
- **Nothing needs the user, but work remains**: say "没有要你做的事" on the second
  line, name what the agent does next, and do it. Ask a question only if there is a real
  fork the user would care about; otherwise end the reply with when the user is needed
  next (e.g. "合并前会再找你").
- **Everything blocked on external waits**: report what is being waited on and expected
  timing; ask whether to poll now, switch to other work (offer specific candidates), or
  leave it.
- **The real next step needs substantive user input** (e.g. wording only they can write,
  a business judgment with no good default): don't force fake options. Ask the one
  open question directly and say why it can't be optioned.
- **Fresh session, no meaningful context, and no target named**: say there's nothing to
  resume here and ask what to start on — offering candidates from memory/project state
  if any exist. (If a worktree/branch WAS named, that's a cold start — go through
  step 0, not this case.)
- **Cold start on a worktree**: the close-session verdict becomes a close-WORKTREE
  verdict — can this worktree be wrapped up (merged/PR'd/deleted)? Judge by: uncommitted
  work present? branch merged to its target? task-doc acceptance recorded? Offer the
  cheapest path to closable ("把这两个未提交文件 commit 掉就能开 PR") as an option.
