# French chess hidden from the home screen

Date: 2026-11-30. Follows [2026-11-26-french-chess-board](2026-11-26-french-chess-board.md).

## Decision

The user asked to remove French chess from the home screen, "just the link": its card no longer shows, but the mode stays registered.

- `unlisted` in `src/modes/index.ts` lists the modes left off the home cards. The home screen filters them out; nothing else reads it.
- The mode is still playable from a link: `/g/<any id>?mode=french` (add `&solo` for a solo game). Games already started keep working, since the server still finds the mode.
- The home order of the listed modes is unchanged: Tourcoing, then classic. French chess goes back between them when it is listed again (remove it from `unlisted`).

## Open question

- Why it is hidden and when it comes back (probably once zoom, dragging and the rules modal of step 3 are done) was not said.
