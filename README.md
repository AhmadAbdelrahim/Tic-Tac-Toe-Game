# Tic Tac Toe (Windows Forms)
A two-player Tic Tac Toe game for Windows, with a hand-drawn board, turn indicator, win highlighting and a restart button.
Built with C# and Windows Forms.

## Origin
I built this while studying C# and Windows Forms on the ProgrammingAdvices roadmap by Dr. Mohammed Abu-Hadhoud. It is one of the course's practice projects, so it is a learning project.

## Features
- Two players take turns on the same screen (X and O)
- Board grid drawn with GDI+ in the form's Paint event
- Win detection across rows, columns and diagonals
- Winning cells highlighted in green
- Draw detection when the board is full
- Turn and game-status labels, with a game-over message
- Restart button that resets the board

## What I practiced
- Enums and structs to model game state (player, winner, play count)
- GDI+ drawing (pens, lines, rounded line caps)
- Separating game logic (check winner, change turn) from the click handlers
- Using control tags to track cell state

## Getting started
1. Clone the repo.
2. Open `Tic-Tac-Toe Game.sln` in Visual Studio.
3. Build and run.

## Author
Ahmad AbdulRahim
