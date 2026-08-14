# Decisions

Long-lived product calls live here. `PROJECT_STATE.md` §1 is the short index.
Code can lag. The decision record must not.

When something is decided, write it **the same day**, even if implementation is `pending`.

---

## How to write a DEC

```text
DEC-YYYY-MM-DD-NN · short title
Status: decided
Decision: one paragraph
Not decided / out of scope: bullets
Implementation may lag: yes
```

Do not re-argue a decided item because the current branch does not contain it.
Point agents at this file + `PROJECT_STATE.md` §5 instead.

---

## DEC-TEMPLATE

| Item | Content |
|------|---------|
| **Status** | decided \| superseded |
| **Decision** | _what is true for the product, in user-facing language_ |
| **Not this** | _what we are explicitly not doing_ |
| **Lag is allowed** | Implementation may be `pending` or `partial` |

### Why this file exists

A new chat window that only reads `git log` on the current branch will invent history.
Product truth is not the tip of whoever opened the window.
