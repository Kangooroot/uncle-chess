# History index

One line per file, oldest first. Read only the files relevant to the current topic. When adding a history file, add its line here (this index is the only history file that gets edited).

| File | Topic | Superseded by |
|---|---|---|
| [2026-10-07-history-setup](2026-10-07-history-setup.md) | Why and how this `history/` directory is kept | |
| [2026-10-07-stack-choice](2026-10-07-stack-choice.md) | Tech stack: Vite + React, react-chessboard, chess.js, Cloudflare Durable Objects; rejected options | |
| [2026-10-07-switch-to-yarn](2026-10-07-switch-to-yarn.md) | Yarn 4 instead of npm, `node-modules` linker | |
| [2026-10-07-vitest-5-upgrade](2026-10-07-vitest-5-upgrade.md) | Vitest 5 for Vite 8, separate `vitest.config.ts` | |
| [2026-10-07-commit-convention](2026-10-07-commit-convention.md) | Gitmoji + Conventional Commits, `/commit` command | |
| [2026-10-07-english-only](2026-10-07-english-only.md) | Everything written in English, conversations in French | french-ui (UI, PRs) |
| [2026-10-07-game-modes](2026-10-07-game-modes.md) | Platform of game modes, building blocks, `GameMode` contract | chess-engine-design (layout) |
| [2026-10-08-branch-workflow](2026-10-08-branch-workflow.md) | One branch and one PR per topic, big-PR warning | |
| [2026-10-08-ci-and-deploy](2026-10-08-ci-and-deploy.md) | CI on PRs, deploy to Cloudflare on merge to `main` | |
| [2026-10-08-tourcoing-mode](2026-10-08-tourcoing-mode.md) | Tourcoing chess, first rules round | tourcoing-rules-update |
| [2026-10-09-tourcoing-rules-update](2026-10-09-tourcoing-rules-update.md) | Tourcoing start position, rare pawns | tourcoing-spec-validated, tourcoing-start-rare-pawns |
| [2026-10-09-tourcoing-spec-validated](2026-10-09-tourcoing-spec-validated.md) | Tourcoing spec validated: last answers | |
| [2026-10-09-solo-play](2026-10-09-solo-play.md) | Development-only solo play (`?solo`, `"both"` seat) | solo-in-production |
| [2026-10-09-lint-and-format](2026-10-09-lint-and-format.md) | Oxlint (not ESLint: TypeScript 7) and Prettier | |
| [2026-10-09-chess-engine-design](2026-10-09-chess-engine-design.md) | Engine architecture: core / chess / modes, `ChessRules`, JSON state | |
| [2026-10-09-lean-claude-context](2026-10-09-lean-claude-context.md) | Lighter `CLAUDE.md`: specs read on demand, this index | |
| [2026-10-09-chess-engine-implementation](2026-10-09-chess-engine-implementation.md) | Classic chess on the new engine (PR 1); position key and other deviations from the proposal | |
| [2026-10-09-french-ui](2026-10-09-french-ui.md) | UI text and pull request descriptions in French, hard-coded for now | |
| [2026-10-09-move-hints](2026-10-09-move-hints.md) | Move hints, click-to-move, red king square in check; `BoardView.moves` | |
| [2026-10-10-tourcoing-implementation](2026-10-10-tourcoing-implementation.md) | Tourcoing chess implemented (PR 2): swap castling, rare pawns, mode picker, `ModeUI` | |
| [2026-10-11-home-screen](2026-10-11-home-screen.md) | Home screen redesign: mode cards with previews, join by link or code, invite card | |
| [2026-10-11-tourcoing-start-rare-pawns](2026-10-11-tourcoing-start-rare-pawns.md) | Tourcoing start position: a rare pawn per side (white h2, black g1); `Preset.letters` | |
| [2026-10-11-site-metadata](2026-10-11-site-metadata.md) | Public name "Jeux de tonton", French metadata, link preview image | |
| [2026-10-11-solo-in-production](2026-10-11-solo-in-production.md) | Solo play also available in production | |
| [2026-11-06-french-chess](2026-11-06-french-chess.md) | French chess: four interleaved boards on hexagons, hexagonal moves, rules from the uncle | |
| [2026-11-21-pr-previews](2026-11-21-pr-previews.md) | One preview Worker per pull request, deleted on close; first step towards spec-driven agent PRs | |
| [2026-11-22-blank-screen-fix](2026-11-22-blank-screen-fix.md) | Blank screen during games: missing piece renderer during react-chessboard animations; error boundary | |
| [2026-11-24-french-chess-colours](2026-11-24-french-chess-colours.md) | French chess colours: four hues with light and dark shades, white and black pieces | |
| [2026-11-24-french-chess-engine](2026-11-24-french-chess-engine.md) | French chess engine: `src/modes/french/`, cells "red:e4", `GameMode` view type parameter, not registered until the UI | |
| [2026-11-26-french-chess-client](2026-11-26-french-chess-client.md) | French chess client plan (3 PRs), each mode provides its board (`ModeUI` with `Board` and `Preview`), drag from a piece moves it, rules modal for all modes | |
| [2026-11-26-french-chess-board](2026-11-26-french-chess-board.md) | French chess playable: SVG hexagonal board, hints, score and forbidden boards, home order Tourcoing, French, classic | |
| [2026-11-30-french-chess-unlisted](2026-11-30-french-chess-unlisted.md) | French chess hidden from the home screen (`unlisted`), still playable from a link | |
| [2026-11-30-site-name](2026-11-30-site-name.md) | Public name "Jeux de ton et tonton": title, metadata, hero, link preview image | |
