---
name: project-truth
description: Aligns product decision, current code, current preview, and current production as four separate facts. Use when starting a new chat, or when the user asks whether something was already done, which version is live or official, why two agents disagree, or what is true right now. Reads PROJECT_STATE.md, DECISIONS.md, git, and stash; never infers "never happened" from the current branch tip; never guesses production; never treats Active Change as done.
---

# Project Truth

Do not guess. Do not collapse four facts into one.  
Do not treat §4 Active Change as already true.

```text
product decision  ≠  current code  ≠  current preview  ≠  current production
```

## When

- New chat / new window claiming current facts
- “以前做过吗” / “we already did this” / “never built”
- “线上是哪一版” / official / live / production
- Two agents (or two windows) disagree

## Do this, in order

1. Read `PROJECT_STATE.md` (Hot List → §1 → §5 → §4 → §3 → §2; or the handoff “Read first” if filled).
2. Read every DEC that §1 points at in `DECISIONS.md`.
3. Run: current branch, `HEAD`, `git status`, `git stash list`.
4. If the question is historical (“did we already…”): also search git log / stash messages for the topic. Absence on **this** tip is not absence in the project. Check §1 `decision` vs `implementation`.
5. If the question is production / live / official:
   - Use §2 only as written.
   - If a field is `verify-needed`, say `verify-needed`.
   - Do **not** treat the current checkout, a preview URL, a remote branch, or §4 as production.
   - v0.1 does not require hitting a live URL. Inventing a SHA is worse than leaving `verify-needed`.

After meaningful work: rewrite Hot List if needed; update §3–§5; refresh **If another agent continues from here**.

## Answer shape

Name the layer you are talking about:

| Layer | Where | You may say |
|-------|--------|-------------|
| Decision | §1 + DEC | “Decided: … implementation/verified/production: …” |
| Code | §3 | “Official code line is …” |
| Preview | §3 preview_* | “Preview shows … (not official, not live)” |
| Production | §2 | “Live evidence: … / verify-needed” |
| Active Change | §4 | “In flight — not yet true: …” |

If layers disagree, that is §5. Report the split. Do not pick a winner.

## Forbidden

- “There's no commit for that, so you never decided it.”
- Reporting §4 as done / shipped / live.
- Filling §2 from memory, a previous chat, or “it must be this SHA”.
- Asking the human to read the terminal, restart a server, or explain which branch is real — you look it up.
- Teaching Git/SRE unless they asked.

## Conflicts

Human memory vs State vs git vs stash vs §2: list each with its evidence. Ask the owner only if it is a **product** conflict (two decisions). Engineering contradictions you resolve by reading, not by voting.
