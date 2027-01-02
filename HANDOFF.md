# Handoff — tDogsAdBlock

## Purpose

T-Dog's AdBlocker is a lightweight, dependency-free Chrome extension that blocks ads and trackers using Chrome's declarativeNetRequest.

## Current state (as of 2027-01-02)

- **Stack:** Chrome Manifest V3 extension (version 1.2.0), plain JavaScript, no build step. Python standard-library scripts generate the blocklists.
- **Features:** daily auto-updating blocklist (curated domains merged with OISD Big, about 330k domains per README), manual domain blocking, per-site trusted list, pause switch, per-tab counter.
- **Distribution:** README documents loading the extension unpacked. `store-assets/` contains Chrome Web Store listing material. Whether it is published in the Chrome Web Store: Unknown — confirm with Benjamin.
- The extension fetches `publish/nelson-agentic-blocklist.txt` from the `main` branch of this repository.

## Recent changes

The ten commits before this handoff were all daily automated blocklist refreshes:
- `616a92d` (2027-01-01), `be94e20` (2026-12-31), `55ae6fe` (2026-12-30), `840b0fb` (2026-12-29), `4ae6075` (2026-12-28)
- `6cea2c4` (2026-12-27), `d7c1d43` (2026-12-26), `873c01e` (2026-12-25), `12b677f` (2026-12-24), `f408764` (2026-12-23)

## Open items / known issues

- No open issues.
- The branch `claude/smart-contract-status-p0xy2d` has one commit not on `main`: `763f884` (2026-07-23), "harden: cap remote blocklist size at parse time". Whether to merge or discard it: Unknown — confirm with Benjamin.

## Decisions & constraints

- Keep it dependency-free with no build step.
- Minimal permissions: `declarativeNetRequest`, `activeTab`, `storage`, `alarms`. No host permissions. See `PRIVACY.md`.
- Do not hand-edit generated files `rules.json` or `publish/nelson-agentic-blocklist.txt`. Edit `scripts/blocklist.txt`, then run `python3 scripts/gen_rules.py`.
- The GitHub Action rebuilds the published list daily at 06:00 UTC and commits directly to `main` only when the domain set changes.
- Licensed GPL-3.0-or-later.

## Next step

Unknown — confirm with Benjamin

## Handoff protocol

Any AI assistant or tool working on this repo reads this file before starting and updates it before ending a session: what changed, open items, decisions, exact next step. Keep entries dated.

## Last updated

Last updated: 2027-01-02 by Ari (Grok Bot)
