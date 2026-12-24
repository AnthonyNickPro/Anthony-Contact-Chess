# Anthony Nick's Contact Chess
<img width="800" height="473" alt="screen2" src="https://github.com/user-attachments/assets/7a88ce07-586f-4caf-a2ac-12154a51705a" />

> A hidden-information chess variant where pieces are invisible until they make contact — like reconnaissance troops discovering the enemy only when they collide.

Standard chess assumes both armies stand in the open and see each other. Real combat hasn't worked that way for over a century: soldiers hide in trenches and ambushes, rarely know where the enemy is, and send small reconnaissance groups that discover the enemy only on contact. **Anthony Contact Chess** brings that reality to the board.

The idea dates back to a thought I had around 2005 — before I knew that hidden-information chess had been explored since the late 19th century. The rules here are my own formulation, and the contact-based visibility mechanic is, as far as I can establish, original.

## Play

Open the game in your browser — no installation, no server:

- **Play online:** https://AnthonyNickPro.github.io/Anthony-Сontact-Сhess/ *(enable GitHub Pages to activate this link)*
- **Run locally:** open `chess_v9.html` in any modern browser.

## How it differs from standard chess

All standard rules apply — castling, en passant, pawn promotion, check, checkmate, stalemate. The only difference is **visibility**: every piece has a visibility state from the opponent's point of view.

- At the start, **all opponent pieces are invisible** to you, and all your pieces are invisible to the opponent.
- Only the game script knows the full position.

## Visibility modes

### Mode 1 — Sticky Visibility
A piece becomes visible to the opponent when it **interacts**: it attacks or is attacked, stands on a neighbouring square (including diagonally) to an enemy piece, or a capture is attempted on its square. Once visible, it **stays visible for the rest of the game**.

### Mode 2 — Current Visibility
A piece is visible to the opponent **only while it is interacting** — attacking, being attacked, standing next to an enemy (including diagonally), or during a capture attempt. As soon as the interaction ends, it **becomes invisible again**.

### Mode 3 — Full Visibility (Debug / God Mode)
All pieces are visible to both sides. This mode is for **testing only** and is not part of the official rules. The mode can only be changed before the first move; once the game starts, it is locked.

## The bot

The bot plays Black and sees only the pieces visible to it under the active mode — it does not see hidden White pieces directly.

- It **remembers** where White pieces have appeared: each time a White piece becomes visible, the bot records its type and square.
- It uses that memory to estimate where the piece might have moved.
- It avoids repeating positions and actively tries to deliver checkmate.

## Origin

Around twenty years ago I began to think that the rules of chess no longer match real combat. They were designed for a time when two armies lined up in the open, in plain sight, on a single field. But battle changed long ago — soldiers hide in trenches and ambushes, rarely know where the enemy is, and send small groups on reconnaissance-in-force, discovering the enemy only when they collide. I wanted to bring that reality into chess.

I didn't know then that others had explored hidden-information chess since the late 19th century — but the rules I formulated are my own, and the contact mechanic is, as far as I can establish, original.

## Prior art & credit

Hidden-information chess is not new:
- **Kriegspiel** (Henry Michael Temple, 1899) — each player sees only their own pieces; an umpire announces move legality.
- **Dark Chess / Fog of War** (Jens Bæk Nielsen & Torben Osted, 1989) — you see only the squares your pieces can move to.

Contact Chess differs in a specific way: pieces are invisible until **contact** reveals them, and the Sticky / Current modes control whether a revealed piece stays visible or vanishes again when the contact ends.

## License

Released under the MIT License — free to use, study, modify, and share.

---

*Created by [Anthony Nick](https://github.com/AnthonyNickPro).*
