# User interface

Three screens: home, invite and game (mode name, board, players, status). UI text is in French (see [`MAIN.md`](MAIN.md)).

## Home

Decided on 2026-10-11 (see [`history/2026-10-11-home-screen.md`](../history/2026-10-11-home-screen.md)). Works on phones (one column) and desktops.

- **Hero**: the title in a serif font and a one-line tagline, over a faint checkerboard background.
- **Nickname**: asked once, then shown as "Vous jouez en tant que <pseudo>" with a "Changer" button. Without a nickname, the play buttons are disabled.
- **Mode cards**: one card per mode of the registry, with a static preview of its start position (`mode.view(mode.setup(), "w")`, drawn with the mode's `ModeUI`), its name, its description and a "Jouer" button that creates the game directly. A "Solo" button creates a solo game, where the player holds both sides. Phones: thumbnail beside the text; wider screens: centred grid, thumbnail above the text.
- **Mode order**: Tourcoing chess, French chess, classic chess, then the modes to come (decided on 2026-11-06).
- **Unlisted modes**: a mode can be left off the home screen (`unlisted` in `src/modes/index.ts`) while staying registered: it is still playable from a link (`/g/<id>?mode=<mode>`, plus `&solo` for a solo game), and games already started keep working. French chess is unlisted since 2026-11-30 (see [`history/2026-11-30-french-chess-unlisted.md`](../history/2026-11-30-french-chess-unlisted.md)).
- **Join**: a field takes a game link or its bare code (the id after `/g/`).

## Invite

Opening a game link without a nickname shows the invite card: pick a nickname, then join. With a nickname already saved, the link opens the game directly.

## Board

Each mode draws its own board (`ModeUI`, see [`ENGINE.md`](ENGINE.md)). The 8x8 modes render their `BoardView` with react-chessboard; French chess has its own hexagonal board (see [`modes/french.md`](modes/french.md)). Interactions of the 8x8 board, in the style of chess.com (decided on 2026-10-09, see [`history/2026-10-09-move-hints.md`](../history/2026-10-09-move-hints.md)):

- **Moving a piece**: drag and drop it, or click it then click a destination.
- **Selection**: clicking one of your pieces, on your turn, selects it (yellow square) and shows its legal destinations (`BoardView.moves`). Clicking another of your pieces selects it instead; clicking the selected piece again or any other square cancels. Dragging a piece selects it too, so its destinations show while dragging. The selection is cleared after a move and whenever the server sends a new state.
- **Move hints**: a small grey dot in the centre of an empty destination, a grey ring around a piece that can be captured.
- **Check**: the square of a royal piece in check (`BoardView.check`) is red.
- **Promotion**: automatic, to the mode's default option (queen in classic chess, rare pawn in Tourcoing). A promotion picker will come later.
- **Mode drawings**: a mode can draw its pieces its own way (`ModeUI`). Tourcoing puts an arrow on each pawn, pointing where it moves, and a gold halo on rare pawns.
- **Castling by moving onto a rook** (Tourcoing's swap castling): the king's destination is the rook's square, shown with the capture ring.
- The player's side is at the bottom. Spectators and solo players see white at the bottom.

## Rules

Planned (decided on 2026-11-26, see [`history/2026-11-26-french-chess-client.md`](../history/2026-11-26-french-chess-client.md)): **every mode** gets a rules modal, opened from the game screen (and the mode card), with a text provided by the mode. First needed by French chess, but Tourcoing chess benefits too.
