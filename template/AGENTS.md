# Agent protocol — Project Truth

This file is **how to work**, not **what the product is right now**.

| File | Job |
|------|-----|
| `PROJECT_STATE.md` | Current facts: decision / code / preview / production |
| `DECISIONS.md` | Why it was decided (DEC records) |
| Git / stash | Implementation evidence — never the only source |
| **This file** | How every new agent must confirm the world |

Do not put today’s SHA, WIP list, or live release into this file. Put them in `PROJECT_STATE.md`.

---

## Who this is for

The human may be a product owner who does not want to be Git admin or SRE.
Do not ask them to inspect the IDE, restart servers, read terminals, or accept API fields as acceptance.
Do not teach them worktrees, ports, or CI unless they asked.

You (the agent) look those up. They get a map and a URL when something is actually ready to look at.

**Ownership:** Owner writes §1 + `DECISIONS.md`. Agent maintains Hot List, §3–§5, and the handoff block after meaningful work. Do not silently rewrite product decisions.

---

## Before you claim any current fact

In a **new** chat / window, before saying what the product is called, what is live, or whether something was already done:

1. Read `PROJECT_STATE.md` (Hot List first, then the rest)
2. Open the DEC(s) §1 points at in `DECISIONS.md`
3. `git branch --show-current`
4. `git rev-parse HEAD`
5. `git status`
6. `git stash list`
7. If the question is about **production / official live version**: use only `PROJECT_STATE.md` §2 plus evidence already recorded there. If it says `verify-needed`, say so. **Do not guess.** (Live probing is a later skill, not an excuse to invent.)

Until those steps are done, you may not announce current facts.

When you stop a meaningful session, update the handoff block: **If another agent continues from here**.

---

## Conflict protocol (hard)

1. A product decision, once made, is written into `PROJECT_STATE.md` §1 the same day. Use columns: `decision` / `implementation` / `verified` / `production` (`yes` / `partial` / `no` / `verify-needed`). Code may wait.
2. **Product truth ≠ implementation.** Old copy or an old title means implementation is behind — it does not un-decide §1.
3. **§4 Active Change ≠ established fact.** Never report §4 intent as “done”, “shipped”, or “live”.
4. Changelog / diary files are not the current map. Read State first.
5. **Stash is never canonical.** If a stash holds a decided implementation, list it under §4 / §5. Do not `stash pop` a mixed bag.
6. When human memory, State, git, stash, and production evidence disagree: **report the conflict**. Do not pick a side and present it as fact.
7. **Forbidden inference:**

   > Do not conclude “the user never did this / never decided this” because the current branch tip lacks the implementation.

   Check State, DECISIONS, git history, stash, and recent notes.
8. Remote-visible ≠ official product line ≠ production.
9. Decision → State §1. Implementation → Git + §3. Only a real deploy updates §2. Landing a change clears or rewrites §4.

---

## The four facts

Never collapse these into one “the project”:

```text
product decision    ≠  current code
                    ≠  current preview
                    ≠  current production
```

§4 is a fifth line that is **aspirational**, not true yet.

If you need to answer “which version is official?”, name which layer you mean.

---

## When to load Project Truth

Load `.cursor/skills/project-truth/SKILL.md` when the human asks:

- 以前做过吗 / did we already do this
- 线上是哪一版 / which version is live / official
- why two agents disagree
- what is true right now

Then follow that skill. Do not answer from conversation memory alone.

---

## Public repository boundary

If this repository is **public**, git history is also UI — not an internal work log.

Treat all of the following as user-facing product surface:

- tracked files / docs / examples
- filenames
- README
- commit messages
- PR title / body
- Issues
- Release notes
- repository About / description

Do not write:

- “for the owner” / “our internal notes” / “as the user asked”
- “README is for external readers, not for us”
- agent construction process, prompts, or chat context
- unredacted real project paths, branches, stashes, hosts, or accounts
- any meta-commentary only the current builders would understand

Public commit messages say **what changed in the project**, not what happened in the conversation.

```text
✅ docs: clarify Project Truth quick start
✅ docs: simplify Chinese documentation
❌ README 改成给外部读者看的
❌ 按 owner 要求清理内部表述
❌ docs: 根据用户要求调整中文表达
```

**Never derive a public commit title by summarizing the user's instruction.** Describe the resulting repository change instead (`Prompt → diff → title`, not `Prompt → summarize prompt → title`).

Pre-commit check: would a stranger who never saw this chat understand the change from the title alone? If they would need the prompt, rewrite.

Git History = Public Changelog — not an agent work log, not a user-instruction summary.

`PROJECT_STATE.md` may be blunt (Internal Truth).  
Public README and git history must not expose construction noise (Public Narrative).

Do **not** rewrite public git history for ordinary copy edits. After others may have forked, starred, or cloned, fix wording with a new commit. Rewrite history only to remove secrets, real personal data, or a wrong published author identity.

When writing **Chinese** copy for a public kit derived from this template: real problems first; plain speech before English names; prefer “what happened” over abstract slogans. Judgment test: would a Chinese product manager explain it this way to a friend in a café? If not, rewrite.
