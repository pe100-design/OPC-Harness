# Design notes / Prior art

OPC Harness 通过吸收开源生态里已经验证过的机制而进化，再把复杂度削掉交给非技术用户。  
本文件记录：**借鉴了哪些机制、明确没有采用什么**——不是竞品对照表，也不需要为了“证明不一样”持续维护。

Sources were read from README and protocol files, not star counts. Sampled 2026-08-14. Later notes may be appended as short mechanism entries (ADOPT / ADAPT / SKIP), without “我们和 X 有什么区别”章节。

## Verdict in one line

Stand on existing ecosystem conventions; steal **reliability mechanisms**; refuse **ceremony that leaks to OPC users**.

---

## License (can we copy code?)

| Source | SPDX | Copy code? | Learn ideas? |
|--------|------|------------|--------------|
| [DH82/Agent-Template](https://github.com/DH82/Agent-Template) | **MIT** | Yes, with copyright notice | Yes |
| [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done) | **MIT** | Yes (e.g. gate scripts), with notice | Yes — prefer rewrite for OPC UX |
| [github/spec-kit](https://github.com/github/spec-kit) | **MIT** | Yes | Yes — take model, not CLI |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | **MIT** | Yes | Yes — take delta idea, not `/opsx:*` |
| [jeweg/project-memory](https://github.com/jeweg/project-memory) | **None on GitHub API** | **No file copy** until LICENSE clarified | Ideas only |
| [vanzan01/cursor-memory-bank](https://github.com/vanzan01/cursor-memory-bank) | **None on API** | **No file copy** | Ideas only |

Rule: if SPDX is missing, do not paste their markdown into the OSS kit. Rephrase the mechanism in your own words.

---

## ADOPT (do this; already validated elsewhere)

| Mechanism | From | Why it raises Project Truth reliability | How it lands in OPC Harness |
|-----------|------|------------------------------------------|-----------------------------|
| **Agent first-reads a short state file** | Project Memory (`STATE.md` first; hot list) | New window never reconstructs the world from chat | Keep `PROJECT_STATE.md` as mandatory first read (already in v0.1) |
| **Rewrite state, do not append forever** | Project Memory | Stops “status log rot” that agents stop reading | Rule in AGENTS: §4/hot WIP is rewritten |
| **Human-owned intent vs agent-owned state** | Agent-Template (`PROJECT_FORM` vs `PROJECT_STATE`) | Stops Agent from silently rewriting product goals | Map: Owner owns DEC + State §1; Agent owns §3–§5 + handoff |
| **Explicit next-agent handoff block** | Agent-Template `If Another Agent Continues From Here` | Fixes three-window world-split | Add that section to `PROJECT_STATE.md` template |
| **Standard filename `AGENTS.md`** | AGENTS.md ecosystem | Rides Cursor/Codex/Copilot; no new config brand | Keep; never invent `OPC_*.json` |
| **Machine git check before trusting “I’m on latest”** | GSD (`EXPECTED_BASE`, HEAD assertion, cwd sentinel) | Same class of bug you hit (stale base / wrong tree) | v0.2 Skill/script: Agent runs checks; human sees SAFE / STALE only |
| **Named lifecycle fields on a decision** | Spec Kit phase idea (adapted) | Prevents “decided” collapsing into “shipped” | In State §1: `decision` / `implementation` / `verified` / `production` |
| **Current world ≠ in-flight change** | OpenSpec (specs vs `changes/`) | Stops writing WIP as done | Optional `ACTIVE_CHANGE.md` or State §4 labeled “not yet true” |

---

## ADAPT (take the idea; reshape for OPC)

| Idea | From | Adapt to | Do not copy as-is |
|------|------|----------|-------------------|
| Hot List (≤5) | Project Memory | Top of `PROJECT_STATE.md` | Full `_knowledge/materials/` + INDEX + compose.py |
| Progressive disclosure | Project Memory reading order | Always: State; On demand: DEC, stash, git | Reading every material every turn |
| Session start/end report | Agent-Template `RUN_PROMPT` | Agent briefly: which of 4 facts, next action | Forcing user to paste a long prompt every time |
| Worktree / SHA gates | GSD `worktree-path-safety.md` | Internal: branch, HEAD vs official tip, dirty, remote | Teaching worktree, `git reset --hard`, submodule intersection |
| Spec → Plan → Implement | Spec Kit | Decision → Implementation → Verification → Production | `/speckit.*` slash command surface |
| Delta ADDED/MODIFIED/REMOVED | OpenSpec | Active Change describes intended delta vs State | `openspec/changes/` tree + `/opsx:archive` ceremony |
| Context budget | Memory Bank / PMB | Few always-on files; rest by trigger | “Remember more” as product promise |
| Compatibility shim | Project Memory CLAUDE↔AGENTS | Detect existing AGENTS/CLAUDE/Cursor rules → augment | Overwriting user rules |

### Human-facing Git verdict (GSD idea, OPC skin)

Agent computes (never show raw unless asked):

```text
SAFE      — workspace matches official line tip (or allowed preview)
STALE     — behind official tip / wrong base
DIVERGED  — not an ancestor of official line
DIRTY     — uncommitted changes; say so before editing
UNPUSHED  — local-only commits (optional)
```

Human only sees:

> 当前工作区与项目主线一致  
> 或：这个 Agent 正在旧版本上工作，先不要继续改。

---

## AVOID (raises cognitive cost or fights positioning)

| Pattern | From | Why refuse |
|---------|------|------------|
| 12+ role agile theatre | BMAD | User is already Founder/Product; do not simulate a company |
| User-facing slash command forests | Spec Kit, OpenSpec | Breaks “one sentence to start” |
| User-managed worktrees / ports / Docker | GSD, engineer harnesses | Complexity belongs in Agent/Harness |
| New proprietary config filenames | — | Lose AGENTS.md network effects |
| Vector DB / MCP memory as v0.1 core | PMB-class | Remembers more ≠ shared Project Truth |
| Greenfield `work/` + `experiments/` CLIs | Agent-Template | Wrong problem for brownfield OPC products |
| Eager IDENTITY/VISION/materials corpus | Project Memory full shape | Too heavy for 10-minute D-test |
| Collapsing production into “branch I’m on” | common failure | Explicit AVOID in protocol |

Boundary sentence (keep in README):

> 不模拟一家软件公司。

---

## Answers to the five audit questions

1. **What raises OPC Harness reliability?**  
   First-read State, ownership split, next-agent handoff, four-field lifecycle, Active Change ≠ State, machine git SAFE/STALE (v0.2).

2. **What to compatible-with, not reinvent?**  
   `AGENTS.md` (and optional one-line `CLAUDE.md` → include). Existing Cursor rules: do not overwrite.

3. **What code/protocol is safe to borrow?**  
   MIT: Agent-Template handoff structure; GSD gate *algorithms* (rewrite); Spec/OpenSpec *models*. Project Memory / Memory Bank: ideas only until license clear.

4. **What increases OPC cognitive cost → refuse?**  
   Slash commands, role agents, worktree tutorials, compose scripts, “remember everything” banks, new file brands.

5. **License?**  
   See table above. Prefer original wording + MIT-attributed adaptations over dumping third-party markdown.

---

## Suggested backlog (still no more landscape)

| When | Change |
|------|--------|
| **v0.1.1** | **Done** — templates + `examples/filled-project-state.md` |
| **v0.2 candidates** | **Staleness guard** — `PROJECT_STATE` existing ≠ fresh; check before trust. **Incremental handoff** — full snapshot only on first take / agent switch / direction change / suspected drift; else sync delta. Verify before shipping. |
| **Later** | Soft-merge into existing AGENTS.md; never require empty-repo bootstrap |

Absorb proven mechanisms; do not maintain competitor-difference archives. Use the open-source ecosystem as a parts bin for Project Truth.
