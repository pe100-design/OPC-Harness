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
✅ docs: simplify README for solo product builders
❌ docs: write README for external readers, not ourselves
```

Internal Truth (a product’s `PROJECT_STATE.md`) may be blunt.  
Public Narrative (this README and git history) must not expose construction noise.

Do **not** rewrite public git history for ordinary copy edits. After others may have forked, starred, or cloned, fix wording with a new commit. Rewrite history only to remove secrets, real personal data, or a wrong published author identity.
