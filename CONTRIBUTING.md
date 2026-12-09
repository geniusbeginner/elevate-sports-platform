# How to add your work

## Easiest way (no Git commands)

1. Open the repo on GitHub.
2. Go to your module folder, e.g. `modules/events`.
3. To edit a file: click it → pencil icon ✏️ → edit → **Commit changes**.
4. To upload files (screenshots, CSVs, PDFs): **Add file → Upload files** → drag them in → **Commit changes**.
5. Write a short message, e.g. `events: added research note`.

## With Git / VS Code

```bash
git clone <repo-url>
cd elevate-sports-platform
git pull                 # ALWAYS pull before you start
# ...edit files...
git add .
git commit -m "events: added 20 events to data sheet"
git push
```

## Rules

- **Pull before you start, push when you stop.** Every day.
- **Stay in your own module folder.** Shared docs (`docs/`) — tell the group before editing so two people don't edit the same file at once.
- **File names:** lowercase, hyphens, no spaces → `ipl-teams-2026.csv`, not `IPL Teams (final) 2.csv`.
- **Every real record needs a source URL.**
- **No personal data** about individuals (phone numbers, player details). Organisations only (DPDP Act).
- **Claude chats:** when a Claude chat produces something useful, save the result here as a `.md` file and share the chat link in the group. The repo is the source of truth, not anyone's chat history.
- Commit message format: `<module or docs>: <what you did>`.
