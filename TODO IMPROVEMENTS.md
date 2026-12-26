# TODO IMPROVEMENTS

> Last updated: 2026-09-12

## Pending Changes

### Bump `version` fields for this pass's changes
- **Category:** Refactor
- **What:** `skills/findable/SKILL.md` frontmatter and `.claude-plugin/plugin.json` both carry `version: 1.1.0`. This pass changed `SKILL.md` content (clarifications, stale-date fix, `web` skill fallback doc) without bumping either version.
- **Where:** `skills/findable/SKILL.md` (frontmatter), `.claude-plugin/plugin.json`
- **Why:** Keeping the two version fields in sync is this repo's existing convention (both were bumped together 1.0.0 → 1.1.0 previously); leaving them stale makes it harder to tell installed plugin versions apart later.
- **Risk:** Low risk, but it's a release decision (what the next version number should be) rather than a content fix, so it's left for the maintainer.
- **Effort:** Low
