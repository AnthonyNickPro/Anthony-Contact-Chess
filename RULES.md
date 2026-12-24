# Rules of Antony Nick's Contact Chess

Antony Nick's Contact Chess follows all standard chess rules: castling, en passant, pawn promotion, check, checkmate, and stalemate all apply. The only difference is visibility: each piece has a visibility state for the opponent.

At the start of Antony Nick's Contact Chess, all opponent pieces are invisible to you, and all your pieces are invisible to the opponent. Only the game script knows the full position.

## Mode 1 — Sticky Visibility

A piece becomes visible to the opponent when it interacts: it attacks or is attacked by an enemy piece, it stands on a neighbouring square (including diagonally) to an enemy piece, or a capture is attempted on its square.

Once visible, a piece stays visible for the rest of the game.

## Mode 2 — Current Visibility

A piece is visible to the opponent only while it is interacting: attacking or being attacked, standing next to an enemy piece (including diagonally), or during a capture attempt.

As soon as the interaction ends, the piece becomes invisible again.

## Mode 3 — Full Visibility (Debug / God Mode)

All pieces are visible to both sides. This mode is for testing only and is not part of the official rules of Antony Nick's Contact Chess.

The mode can only be changed before the first move. Once the game starts, the mode is locked.

## Bot Behaviour

The bot plays Black and sees only the pieces that are visible to it under the active visibility mode. It does not see hidden White pieces directly.

However, the bot remembers where White pieces have appeared: every time a White piece becomes visible, the bot records its type and square, and later uses that memory to estimate where the piece might have moved.

The bot also avoids repeating positions and actively tries to deliver checkmate.
