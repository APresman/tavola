# Tavola

Tavola is a draughts engine by Alexander Presman. You can play against it and analyse with it in your
browser at **https://tavola.presman.nl**, in seven games: Shashki, Brazilian, international (10x10),
Dama (Turkish), checkers, Italian and Portuguese.

This is the place to download Tavola 10x10 as a **Hub engine for Windows**, for engine matches and analysis.

## Download

Take the zip from [Releases](../../releases/latest) and unzip it. Keep `tavola-hub.exe` and `network.bin`
together in one folder. Nothing is installed.

You need Windows 10 or 11 (64-bit) and a processor with AVX2 (most from 2014 on). Windows may warn about an
unknown program: choose "More info", then "Run anyway".

## Use

Add `tavola-hub.exe` as an engine in your Hub program. It needs no arguments.

- Protocol: Hub 2, with think, analyze and ponder; stop and ping; time per move, Fischer clock, a number of
  moves in a time, depth, nodes and infinite.
- Parameter `hash`: memory in MB (default 100).
- One thread, no opening book, and no endgame database yet: it calculates every ending itself.
- It sees repetition within its own calculation, not with the earlier moves of the game.

To try it without a Hub program: start it, type `hub`, `init` and `go think`, each followed by Enter, and it
answers with a move.

## Strength

Our own matches with round 22: 1 minute + 1 second per move, one thread, no book, 600 games each.

| Against | Wins | Draws | Losses |
|---|---|---|---|
| Scan 3.1 | 20 | 577 | 3 |
| AnaDam 2026-12-13 (with its 5-piece database) | 2 | 587 | 11 |

Results of your own matches are very welcome.

## Feedback

Open an [issue](../../issues), use the Feedback button on https://tavola.presman.nl, or write on
[damforum.nl](https://damforum.nl/viewtopic.php?t=9205). For a strange move, please add the position (FEN)
and the thinking time.

## Source code

The source code is not published yet. Tavola is still getting stronger, and a better version comes first.

## Thanks

To Jimmy Venema: the first layer of the network, which looks at 4x4 blocks of the board, and training on
positions from inside the search are ideas from his public description of AnaDam.

Free to use for play, analysis and engine matches.
