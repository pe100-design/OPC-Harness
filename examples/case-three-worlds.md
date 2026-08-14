# Case: three agents, four facts (anonymized)

This happened on a real solo-built product. Names, domains, and ports are gone. The pattern is the point.

## What the owner already knew

The **product decision** was: users should see one name. The old internal name must not appear in the UI.

That decision was real. It had been written down. Some work had even been done.

## What four layers actually were

| Layer | Fact |
|-------|------|
| Decision | New name. Old name is not for users. |
| Current code (official line) | Rename **not** merged here. |
| Current preview | Rename **present**. Visual experiments had been tried and rolled back. |
| Current production | Page title still showed the **old** name next to the new one. Live process identity was `unknown`. |

A stash held an older attempt at the same rename, mixed with unrelated WIP. The stash was not the product.

## What the agents did wrong

Three windows, three worlds:

1. One agent treated the **preview** as “the product is done”.
2. One agent looked at the **current tip**, saw no rename commit, and said the owner had **never** done it.
3. One agent started editing on an **older line** and would have overwritten later work.

None of them were lying. They each collapsed four facts into whatever this window could see.

## What would have been enough

A short `PROJECT_STATE.md` that said, in one table:

- Decision: new name — **partial**
- Official code: not merged
- Preview: has the rename, not merged, not live
- Production: old title still live; identity `verify-needed`
- Divergence: **FIX REQUIRED** — implementation behind the decision
- Stash: contains an old attempt; do not pop the whole bag

Plus one rule:

> Do not infer “never decided / never done” from the current branch tip.

The owner should not have needed to know which local port was the preview, which branch was official, or how to read a health payload. Those are agent lookups. The owner needed one map: **which of the four is “true” for the question I just asked.**

## What this case is not asking you to copy

Not the product. Not the stack. Not a deploy pipeline.
Copy the **split**: decision / code / preview / production, and the ban on guessing.
