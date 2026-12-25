# Agent office

A bird's-eye, isometric view of Dy's four AI agents: Juno (project manager) in her glass office, and Dex (developer), Vera (tester) and Paige (documentation) at the team table, all in one office. Agents waiting on Dy stand at Dy's door.

- Hover a character to see their current work, next step and what needs Dy. Tap a character to open that agent's chat.
- Office/List toggle shows the same status as plain cards.

## Updating the status

All status lives in one block at the top of the script in `index.html`, inside `statusData()`. Edit the agents' `state`, `work`, `next`, `risk` and `needsDy` there. The headline, the door count and who stands at the door update from `needsDy`.

Single static file, no build step. Served with GitHub Pages.
