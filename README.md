Features

Two-player gameplay (X and O take turns)
Win detection for all possible winning combinations
Draw detection when the board is full
Game status display showing current player's turn or game result
Restart button to reset the game at any time
Responsive grid layout with hover effects

Files
HTML2.html
The main HTML structure containing:

Game title
Board container div
Status message display
Restart button

script2.js
Core game logic including:

Board state management using an array
Player turn switching
Click event handling for cell selection
Win condition checking (rows, columns, diagonals)
Draw detection
Game reset functionality

style2.css
Styling for the game including:

Centered layout with card-style container
3x3 grid system for the game board
Clean, minimal design with rounded corners
Shadow effects for depth
Responsive cell sizing

How to Play

Open HTML2.html in a web browser
Player X starts first
Click on any empty cell to place your mark
Players alternate turns automatically
First player to get three marks in a row (horizontally, vertically, or diagonally) wins
If all cells are filled with no winner, the game ends in a draw
Click "Restart" to play again

Game Logic
The game checks for wins after each move by examining all eight possible winning combinations:

Three horizontal rows
Three vertical columns
Two diagonal lines

The game prevents further moves once a winner is determined or the board is full.
Installation

Download all three files (HTML2.html, script2.js, style2.css)
Place them in the same directory
Open HTML2.html in any modern web browser

Technical Details

No external dependencies required
Pure vanilla JavaScript
CSS Grid for board layout
Event-driven architecture
Lightweight and fast performance

Browser Compatibility
Works on all modern browsers including:

Chrome
Firefox
Safari
Edge
