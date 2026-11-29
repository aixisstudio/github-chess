# GitHub Chess

**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

A community chess game played entirely through GitHub pull requests. Anyone can play. No accounts to create, no app to install - if you have a GitHub account, you are already a player.

## Current game

The live board is in **[CURRENTGAME.md](CURRENTGAME.md)** - go look at whose turn it is.

## How to play

1. Open [CURRENTGAME.md](CURRENTGAME.md) and check whose turn it is (white or black).
2. Decide your move. Moves use standard algebraic notation: `e2e4`, `g1f3`, `e7e8q` for promotion.
3. **Fork this repository**, edit `CURRENTGAME.md`:
   - update the board with your move
   - append your move to the move list at the bottom with your username
   - flip the turn marker
4. Also append the move to [MOVEHISTORY.md](MOVEHISTORY.md).
5. Open a pull request titled `move: e2e4` (your move in the title).
6. A maintainer verifies the move is legal and merges. First legal move wins if two players race.

## Rules

- One move per player per turn - you cannot move twice in a row.
- Illegal moves (pieces that cannot move that way, leaving your king in check) are rejected. Cheating by editing the move history is a permanent ban from the board of honor.
- If you are new to algebraic notation: pieces are K Q R B N, squares are files a-h and ranks 1-8, `x` means capture, `O-O` is kingside castling, `O-O-O` queenside.
- Pawn promotion: append the piece letter, e.g. `a7a8q`.

## Why this exists

Because a pull request is a surprisingly good model of a chess move: proposed publicly, reviewed for legality, then merged into history. Chess has been played by mail for centuries - this is the same game, version-controlled.

## Hall of fame

Every merged mover is immortalized in [MOVEHISTORY.md](MOVEHISTORY.md) next to their move. Brilliancies (great moves) may get a star annotation from maintainers.

## Running your own

Fork this repo and you have a complete working game frame: reset `CURRENTGAME.md` to the initial position, empty `MOVEHISTORY.md`, and invite your community. No server, no database - git is the entire backend.
