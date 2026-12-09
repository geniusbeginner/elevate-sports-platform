# Elevate — India Sports Platform (KPMG Internship)

A "Yellow Pages for Indian sport": one platform that lists India's sports organisations so fans, sponsors and federations can find them in one place. This repo holds **all our documentation, research, data and (later) code**.

> ⚠️ All data in this project is for **demo purposes only**.

## Team and modules

| Module | Owner | Folder |
|---|---|---|
| Governing bodies (federations like BCCI, AIFF, Hockey India) | Krrish | [`modules/governing-bodies`](modules/governing-bodies) |
| Sports clubs (50 clubs: RCB, Rajasthan Royals, WPL, Prime Volleyball…) | Manya | [`modules/sports-clubs`](modules/sports-clubs) |
| Events (50 major events in India up to 2030) | Avanthika | [`modules/events`](modules/events) |
| Stadiums / sports infrastructure (50 biggest, all sports) | Shreya | [`modules/stadiums`](modules/stadiums) |

Technical roles: to be decided.

## Stakeholders

- **Prashant** — client / business owner (KPMG sports). Decides *what* we build.
- **Pradhan** — technical mentor. Guides *how* we build it.

## Deliverables (due 31 December)

1. **Workflow + wireframes** — done *before* coding.
2. **Working software** (front end + back end) for the 4 modules — listing, search, admin module to enter data, display on the main page.
3. **Slide deck** — max 20 slides: purpose, vision, details, sample layouts. Business plan in parallel.

## How we work

Requirements → Design → Validate → Code → Test. No phase starts before the previous one is reviewed.

- Check-in calls with Prashant & Pradhan: **Monday and Thursday** (we set them up).
- Every call gets notes in [`docs/meeting-notes`](docs/meeting-notes).
- Every decision goes in [`docs/decisions-log.md`](docs/decisions-log.md).
- How to add your work: see [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Repo map

```
docs/
  00-client-inputs/   what the client gave us (notes, images, transcripts)
  01-requirements/    requirements list + SRS
  02-design/          workflow diagram, wireframes
  03-deck/            presentation
  meeting-notes/      one file per call
  decisions-log.md
modules/<module>/
  README.md           research note (from template)
  fields.md           data fields for this module
  data/               CSV / sheets
  screenshots/        reference screenshots
templates/            blank templates to copy
```

## Timeline

| Dates | Phase | Review call |
|---|---|---|
| Dec 8–10 | Domain research | Thu Dec 10 |
| Dec 10–14 | Requirements / SRS | Mon Dec 14 (sign-off) |
| Dec 14–17 | Design (workflow, wireframes, tech) | Thu Dec 17 |
| Dec 17–26 | Build + data entry | Mon Dec 21, Thu Dec 24 |
| Dec 26–29 | Test + docs + deck | Mon Dec 28 |
| Dec 30–31 | Final demo + submission | — |
