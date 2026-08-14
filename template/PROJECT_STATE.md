# Project State

> **What is true of this product right now?**  
> Short. Only current facts. Not a PRD. Not a changelog.  
> Unknown → write `verify-needed`. Never fill Production from chat memory.  
> **Rewrite** Hot List / §4 as understanding changes — do not append forever.

This file is the map. Four layers that must not be collapsed:

```text
§1  product decision     what we already decided
§3  current code         what the product-line tip actually contains
    current preview      what a preview branch/build shows (if any)
§2  current production   what is actually live (evidence only)
```

Decision ≠ code ≠ preview ≠ production.  
**§4 Active Change is not yet true** — do not treat it as §1 or §2.

| Who owns what | |
|---------------|--|
| **Owner** | §1 decisions + `DECISIONS.md` |
| **Agent** | §3–§5, Hot List hygiene, handoff block — after meaningful work |

| Trigger | Update |
|---------|--------|
| Owner decides | §1 same day (`no` / `partial` / `yes` allowed to lag) + §5 if needed |
| Code / tip changes | §3, §5; clear or rewrite §4 when the change lands or dies |
| A real deploy / live check | §2 only |
| Decision ≠ implementation | §5 — do **not** rewrite §1 |

---

## Hot List

The ≤5 things that matter **now**. Rewrite each session; do not grow a graveyard.

1. _
2. _
3. _

---

## 1. Canonical Product Decisions

One row per decided thing. Values are `yes` / `partial` / `no` / `verify-needed`.

| Decision | decision | implementation | verified | production | Ref |
|----------|----------|----------------|----------|------------|-----|
| _One sentence. What is decided, not what you hope._ | yes | no \| partial \| yes | no \| yes | no \| yes | `DEC-YYYY-MM-DD-NN` → `DECISIONS.md` |

- **decision** — already decided? (usually `yes` once written here)
- **implementation** — in the **official** code line?
- **verified** — checked in a real preview or test path for this decision?
- **production** — live with evidence in §2?

---

## 2. Production

Leave this section even if you have no live site yet. Empty or `verify-needed` is a fact. Guessing is not.

| Field | Value | Evidence |
|-------|-------|----------|
| status | verify-needed | |
| official_version | verify-needed | _Which line is “the real product”? Preview is not this._ |
| live_url | verify-needed | |
| release_identity | verify-needed | _Do not paste a git SHA unless a live check showed it._ |

> Production rows may only change from real evidence (a page, a health URL, a deploy log). No evidence → `verify-needed`.

v0.1 does not require the agent to hit the live URL. It **does** require the agent not to treat “the branch in this window” as production.

---

## 3. Product Line

> **tip** = the version this code line currently points at. Agents use it; humans need not manage it.

| Field | Value | Notes |
|-------|-------|-------|
| official_line | _name of the line you treat as the product_ | Not “whatever this chat has checked out” |
| official_tip | verify-needed \| _short identity if you have it_ | Code truth, not production |
| preview_line | none \| _preview name_ | Visible ≠ official |
| preview_tip | none \| resolve from git if needed | Preview ≠ production, ≠ official |

“Pushed to a remote” is not “merged” and not “live”.

---

## 4. Active Change

**Not yet the established world.** This is the delta you are trying to make true.  
When it lands into official code / production, move the outcome into §1–§3 / §2 and clear or rewrite this section.

| Field | Value |
|-------|-------|
| intent | _What we want the world to become_ |
| status | proposed \| in_progress \| blocked \| ready_to_merge \| abandoned |
| touches | _Which §1 decisions / areas_ |
| must_not_claim | _e.g. “done”, “live”, “never decided”_ |

Also list non-canonical holding pens if needed:

- stash / side branch: _name — why it is not official_

---

## 5. Known Divergence

1. _Where decision, code, preview, and production disagree. Status: FIX REQUIRED or accepted lag._
2. _Do not conclude “we never decided this” only because the current branch lacks the commit._

---

## If another agent continues from here

- **Read first:** Hot List → §1 → §5 → §4 (remember §4 is not truth yet) → §3 → §2
- **Then do:** _
- **Ask the owner only if:** _a product decision is missing or two decisions conflict_
- **Do not:** treat preview as production; infer “never done” from this tip alone; pop a mixed stash
