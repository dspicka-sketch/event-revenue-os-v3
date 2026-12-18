# Session: claude/nobigdeal-launch-kit-yqcslu

- **Opened:** 2026-12-02
- **Project manager:** project-manager agent
- **Status:** ACTIVE

## Goal
Produce a personal DJ artist launch kit for the owner, unrelated to the RevOS product.

## Scope
- In: five plain-Markdown files in a new isolated top-level folder `nobigdeal-launch/`: START-HERE, ARTIST-KIT, FIRST-MIX, BOOKING, 90-DAYS.
- Out: any change to `src/`, `mobile/`, `docs/`, CI, schemas or other product code; external writes, outreach, spend or publication (owner sends all messages and approves all public copy); personal contact details (no email).

## Acceptance criteria
- [ ] All five files exist under `nobigdeal-launch/` as plain Markdown.
- [ ] `git diff --stat` shows changes only in `nobigdeal-launch/` and this charter.
- [ ] No email addresses, phone numbers or other unnecessary personal details in the kit.
- [ ] No external messages sent, nothing published, no spend.
- [ ] `npm run check` passes before commit (secret scan covers the new folder).

## Risks / dependencies on other sessions
- None identified. Isolated folder, no shared code. Minor risk: non-product content in the product repo; mitigated by isolation and easy later extraction to its own repo.

## Decision Log
| Date | Decision | Subject | Rationale |
|------|----------|---------|-----------|
| 2026-12-02 | APPROVED | Isolate kit in top-level `nobigdeal-launch/` rather than a separate repo | Only repo in scope for this session; folder touches no product code and can be extracted later. |
| 2026-12-02 | APPROVED | Do not update `docs/STATUS.md` / `docs/ROADMAP.md` | No product change; RevOS docs should stay product-only. |
| 2026-12-02 | APPROVED | No escalation to portfolio-manager | Not cross-session: no shared code, schemas, CI, dependencies, secrets or spend. |
