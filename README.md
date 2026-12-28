Simple Chess
​A lightweight, single-file web chess app built with HTML, CSS, vanilla JavaScript, and Tailwind CSS. Play against a built-in AI opponent at three difficulty levels or challenge a friend locally in 2-player pass-and-play mode—no build step, backend, or installation required.
​Features
​Full Chess Rules: Legal move validation for all pieces, kingside and queenside castling, en passant captures, and interactive pawn promotion (Queen, Rook, Bishop, or Knight).
​Endgame & Draw Detection: Automatic detection for check, checkmate, stalemate, threefold repetition, 50-move rule, and insufficient material.
​Built-in AI Opponent: Play as White against a minimax + alpha-beta pruning engine with piece-square tables and move ordering across three difficulty levels (Easy, Medium, and Hard).
​2-Player Local Mode: Switch to 2 Players in the top bar for local pass-and-play games.
​Clean, Responsive Board: Crisp inline SVG Staunton-style pieces, rank/file coordinates (a–h, 1–8), legal move indicators (dots for empty squares, rings for captures), last-move highlights, and check alerts.
​Game Tracking & Controls: Scrollable Standard Algebraic Notation (SAN) move history, captured pieces with material advantage (+N), Undo, Flip, New Game, and a Sound mute toggle powered by the Web Audio API.
​Getting Started
​1. Download or save chess.html to your computer.
​2. Double-click chess.html to open it in any modern web browser (Chrome, Firefox, Safari, or Edge).
​3. Start playing immediately as White, or switch to 2 Players from the header bar.
​Note: An internet connection is used to load Tailwind CSS (3.4.17) and the Inter font from their CDNs. All game logic, SVG pieces, and Web Audio sound effects run locally in the browser with no backend server.