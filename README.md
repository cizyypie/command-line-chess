# Command-Line Chess
[original repo click here](https://github.com/cizyypie/command-line-chess](https://github.com/cizyypie/Week2-Backend-Fundamental-MVC/tree/main/logic_nolep/chess_cli))

<img width="357" height="268" alt="Screenshot 2026-05-22 192359" src="https://github.com/user-attachments/assets/94f6e079-8004-4c64-9ec8-2cfd74439d30" /> <img width="336" height="266" alt="Screenshot 2026-05-22 192349" src="https://github.com/user-attachments/assets/45142884-0220-4a33-9b2e-065208cbd9a2" />

## Overview
This is a fully functional, two-player chess game that runs entirely in the terminal. I built this to showcase my grasp of Object-Oriented Programming (OOP), modular code design, and complex state management. Players interact with the game by typing standard chess coordinates (like "e2 e4"), and the board updates in real-time right in the console.

## Tech Stack
* **Language:** JavaScript (ES6+ Modules)
* **Environment:** Node.js
* **Libraries:** Built entirely with Node's native `readline` and `process` modules (zero external dependencies).

## Key Features
* **Interactive CLI:** Uses Node's native `readline` module to create a continuous game loop, seamlessly asking players for their moves until the game ends.
* **Custom Move Validation:** Every piece strictly follows standard chess rules. The system prevents illegal moves, making sure a Knight only moves in an L-shape and blocking players from moving pieces that don't belong to them.
* **Input Translation:** Features a custom parser that converts human-readable algebraic notation (like "e2") into 2D array indices that the backend grid can process.
* **Win Condition Detection:** The game continuously scans the board state after every turn to detect a Checkmate and declare a winner.

## Under the Hood (Architecture)
I separated the codebase into clear, distinct modules so the logic stays clean and maintainable:

* **`index.js` (The Entry Point):** Sets up the terminal interface, grabs the player names, and kicks off the main game loop.
* **`game_model.js` (The Brain):** Manages the core game state. It handles turn-switching, checks for win conditions, prints the updated board to the console, and coordinates the user's input with the board state.
* **`board.js` (The State Manager):** Creates and maintains the 8x8 grid. It handles placing the initial pieces and physically moving a piece from one array index to another once a move is approved.
* **`pieces.js` (The Logic):** This is where OOP shines. I created a base `Piece` class that handles generic logic, like checking if a straight or diagonal path is blocked. Specific pieces (`Pawn`, `Rook`, `Knight`, etc.) then extend this base class to implement their own unique `isMoveValid` rules.
* **`parseInput.js` (The Utility):** A helper function that cleans up the user's string input and maps letters (a-h) to numbers (0-7) to match the array layout.

## How to Run
1. Make sure you have Node.js installed.
2. Clone this repository.
3. Open your terminal and navigate to the project folder.
4. Run the following command:
   ```bash
   node index.js
