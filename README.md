**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

# GitHub Chess

Play chess against a bot, in public, using nothing but **GitHub Issues**. Everyone plays the same game together: the community moves as White, a bot answers as Black.

## Play in 20 seconds

1. Open a **[new issue](../../issues/new)**.
2. Make the **title** your move:
   - Standard notation: `Nf3`, `e4`, `O-O`, `Qxd5`
   - Or coordinates: `e2e4`, `g1f3`, `e7e8q` (promotion)
3. Submit. A workflow validates the move, applies it, makes the bot's reply, comments the result and closes the issue.

Special titles:

| Title | Effect |
|-------|--------|
| `new` | start a new game |
| `resign` | resign the current game |

Illegal moves get a comment explaining the accepted formats. Nothing breaks.

## Where to look

| File | What it holds |
|------|---------------|
| [`game/board.md`](game/board.md) | the current board, rendered with unicode pieces, and whose turn it is |
| [`game/moves.csv`](game/moves.csv) | every move: player, move, date |
| [`game/players.md`](game/players.md) | leaderboard of who has played the most moves |
| `game/state.fen` | the machine-readable position |

## How the bot plays

Simple and beatable: it plays a checkmate when one is available, otherwise usually takes the most valuable capture, otherwise a random legal move. Beat it, then try the next game.

## How it works

A GitHub Actions workflow runs on every new issue, executes `.github/chess_bot.py` (built on the `python-chess` library), commits the updated `game/` files, and closes the issue. No server, no database: git is the entire backend.

## Run your own

Fork this repo and you have a complete working community chess game. Enable Actions in your fork, open an issue titled `new`, and invite people.

## Related from aiXis Studio

[github-chess](https://github.com/aixisstudio/github-chess) | [first-pull-request](https://github.com/aixisstudio/first-pull-request) | [open-source-guide](https://github.com/aixisstudio/open-source-guide) | **[Wiretap](https://github.com/aixisstudio/Wiretap)**
