# Context for Claude Code

This repo is for **Elevate**, a KPMG sports-team internship project: a "Yellow Pages for Indian sport" built by 4 interns. Read `README.md`, `docs/decisions-log.md` and `docs/01-requirements/requirements-list.md` before doing anything.

## Team
- Krrish — Governing bodies (`modules/governing-bodies`)
- Manya — Sports clubs (`modules/sports-clubs`)
- Avanthika — Events (`modules/events`)
- Shreya — Stadiums (`modules/stadiums`)
- Client: Prashant (KPMG). Technical mentor: Pradhan.

## Current phase: research + requirements (no code yet)
The client asked for the full cycle: requirements → design → validate → code → test. **Do not write application code until the SRS and wireframes are signed off.** If asked to build, check the decisions log first.

## Rules
- Keep files in their folders (see README repo map). Lowercase-hyphen file names.
- Every real data record needs a source URL. Check facts against official sources.
- No personal data about individuals (DPDP Act). Organisations only. Mark data "for demo purposes only".
- When a decision is made, add a line to `docs/decisions-log.md`.
- Commit messages: `<module or docs>: <what changed>`.
