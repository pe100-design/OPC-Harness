# Agent protocol — this public repository

This GitHub repo is **public**. Treat every tracked file and every commit as a product surface, not a work log.

Follow `template/AGENTS.md` when editing templates. Additionally:

## Public repository boundary

When the repository is public, all of the following are user-facing:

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

Public commit messages describe **what changed in the project**:

```text
✅ docs: simplify Chinese documentation
✅ docs: simplify README for solo product builders
❌ docs: adopt plain Chinese voice for solo product builders
❌ docs: write README for external readers, not ourselves
❌ docs: 根据用户要求调整中文表达
```

**Never derive a public commit title by summarizing the user's instruction.**  
Describe the resulting repository change instead.

```text
Prompt → actual diff → commit title from the diff
≠ Prompt → summarize the prompt → commit title
```

Pre-commit check: would a stranger who never saw this chat understand the change from the title alone? If they would need the prompt, rewrite.

Git History = Public Changelog. It is **not** an agent work log and **not** a summary of user instructions.

Internal Truth (a product’s `PROJECT_STATE.md`) may be blunt.  
Public Narrative (this README and git history) must not expose construction noise.

Do **not** rewrite public git history for ordinary copy edits. After others may have forked, starred, or cloned, fix wording with a new commit. Rewrite history only to remove secrets, real personal data, or a wrong published author identity.

## Chinese writing voice (OPC Harness)

When writing Chinese for this repo (README, intro, release notes, About):

1. Prefer the voice in root `README.md` and `docs/INTRO.zh.md` as the baseline — do not “polish sentence by sentence” into abstract product-speak.
2. Real problems first, concepts second. Plain speech first, English names second.
3. Prefer “what happened” over words like 能力层 / 生命周期 / 范式 / 缓冲层宣言.
4. Few manifesto-style parallel lists.
5. Technical terms only when they earn their keep (e.g. stash 首次写成「临时存放区（stash）」).

Judgment test after every Chinese sentence:

> 写完一句话以后，问自己：一个中国的产品经理，在咖啡店给朋友解释自己最近做的东西，会这样说吗？  
> 如果明显不会，就不要因为它「专业、正确、完整」而保留，重新写。

## Upstream Learning Loop

OPC Harness evolves by absorbing proven practices from the AI Coding ecosystem — then stripping complexity so non-technical OPC users still only see necessary conclusions.

When you notice an adjacent open-source idea or mechanism:

**Do not** maintain competitor-difference dossiers.  
**Do not** expand public docs just to prove originality.  
**Do not** require finding one specific author/repo if the mechanism itself is clear.

Only ask: **is there a verified mechanism that lowers OPC cognitive cost?**

Four steps per candidate:

1. **UNDERSTAND** — What concrete problem does it solve, and how? Not just the buzzword.
2. **FIT** — Does it match OPC Harness principles? Complexity stays with Agent/Harness; humans see conclusions, not Git/SRE homework.
3. **ADOPT / ADAPT / SKIP**
   - ADOPT — improves the current harness as-is
   - ADAPT — useful idea, must be simplified for OPC
   - SKIP — raises user cognitive cost or fights positioning
4. **VERIFY** — Implement only after a real project or minimal fixture proves it; then ship in a public version.

Record a specific upstream source only when code reuse, license, or attribution requires it.  
Do not dump every research pass into the public README.

```text
see good open source
  → extract useful mechanism
  → fit OPC principles?
  → adopt/adapt into harness
  → verify
  → release
```

Not:

```text
see project → maintain comparison archive → prove we are different
```

