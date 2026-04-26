# Sudoku

Classic number puzzle game with a puzzle generator that guarantees a unique solution.

## How to Play

- Click or tap a cell to select it
- Type **1–9** or tap the number pad to fill in a number
- Press **Backspace**, **Delete**, or tap **⌫ erase** to clear a cell
- Use **Arrow Keys** to move between cells
- Red numbers indicate a conflict with the solution — fix them to continue
- Complete the board correctly to win

## Difficulty

| Level | Cells Removed |
|-------|--------------|
| Easy | 30 |
| Medium | 40 |
| Hard | 50 |

Higher difficulty means fewer given numbers and more deduction required.

## Rules

- Every row must contain the numbers 1–9 with no repeats
- Every column must contain the numbers 1–9 with no repeats
- Every 3×3 box must contain the numbers 1–9 with no repeats

## Tech

Built with vanilla HTML, CSS, and JavaScript. Puzzles are generated at runtime using a backtracking algorithm that fills a valid solved board, then removes cells while checking for a unique solution.
