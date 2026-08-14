# Filled Example — When Product Decision, Preview and Production Disagree

This is **not** the blank template. Copy `template/PROJECT_STATE.md` into your repo; use this file only to see what a filled map looks like when three agents would otherwise disagree.

Anonymized case: product names, domains, ports, and exact SHAs removed.

---

# Project State

> What is true of this product right now?

## Hot List

1. User-visible rename: decided, still not live
2. Preview has the rename; official line does not
3. Production title still shows the old name — FIX REQUIRED
4. A stash holds an older rename attempt — do not pop whole bag

---

## 1. Canonical Product Decisions

| Decision | decision | implementation | verified | production | Ref |
|----------|----------|----------------|----------|------------|-----|
| Users see one product name; old internal name must not appear in UI | yes | partial | partial | no | `DEC-001` → `DECISIONS.md` |

Reading tip: **decision=yes** and **production=no** in the same row is normal — that is lag, not “never decided”.

---

## 2. Production

| Field | Value | Evidence |
|-------|-------|----------|
| status | running | live health ok (sampled) |
| official_version | verify-needed | live process identity unknown |
| live_url | _(redacted)_ | |
| release_identity | verify-needed | commit field returned unknown |
| page_title (note) | still includes old name | live HTML `<title>` |

---

## 3. Product Line

> **tip** = the version this code line currently points at (Agent-facing; you do not need to manage it).

| Field | Value | Notes |
|-------|-------|-------|
| official_line | product mainline | rename **not** merged here |
| official_tip | _(redacted)_ | code truth ≠ live |
| preview_line | visual-preview branch | has rename + visual restore |
| preview_tip | _(redacted)_ | pushed, **not** merged, **not** deployed |

---

## 4. Active Change

| Field | Value |
|-------|-------|
| intent | Land user-visible rename into official line, then redeploy so production title matches |
| status | in_progress |
| touches | DEC rename; preview already partial |
| must_not_claim | “rename is done”, “live is fixed”, “owner never did this” |

Also:

- stash `<mixed-wip-stash>`: older rename + unrelated WIP — **not** canonical

---

## 5. Known Divergence

1. **Naming — FIX REQUIRED:** decision yes; preview partial; official code missing merge; production still old title.
2. Three code lines coexist (harness / product / preview). None alone is “the only product”.
3. Do not infer “never decided” from official tip lacking the commit.

---

## If another agent continues from here

- **Read first:** Hot List → §1 → §5 → §4 → §3 → §2
- **Then do:** Review preview diff for rename-only; land into official line; do not touch production fields without live evidence
- **Ask the owner only if:** whether preview visual extras should ride with the rename merge
- **Do not:** pop the mixed stash; tell the owner the rename was never decided; treat preview URL as production
