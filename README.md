# Matching Game (Pikachu Puzzle)

This is a console-based **Matching Game (Pikachu Puzzle)** built in C++.  
The game consists of a board with multiple cells, each containing a character.  
Players must find and match pairs of identical characters that can be connected through  
specific patterns (I, L, Z, or U). When a valid match is made, the cells disappear.  
The game continues until all pairs are cleared.

This project demonstrates **C++ programming techniques** such as pointer manipulation,  
linked lists, graphics rendering in the console, and basic sound effects.  

---

## Authors
- **23127125 – Nguyen Hieu Thuan**  
- **23127052 – Duong Gia Huy**

---

## Project Structure
- **Header Files (.h)**  
  - `Check.h`: Functions to check validity between cells.  
  - `Core.h`: Core gameplay display and logic.  
  - `Visual.h`: Visual effect functions for successful matches.  
  - `Menu.h`: Menu display and navigation.  
  - `Struct.h`: Struct definitions used across the program.

- **Source Files (.cpp)**  
  - `Check.cpp`: Implementation of cell validation functions.  
  - `Core.cpp`: Core game logic implementation.  
  - `Visual.cpp`: Drawing lines and visual effects.  
  - `Menu.cpp`: Menu implementation.  
  - `Struct.cpp`: Struct initialization and helpers.  
  - `Project.cpp`: Entry point to run the program.

- **Other Files**  
  - `rank.txt`: Stores leaderboard and player rankings.  
  - `Sound Effect/`: Sound assets used for game actions.  
  - `Background/`: Background art displayed on the console board.

---

## Key Features
- **Pattern Matching Algorithms**:  
  Supports **I**, **L**, **Z**, and **U** shaped connections with detailed checking algorithms.

- **Pointer vs Linked List Implementations**:  
  Compares two approaches for representing the board, highlighting efficiency trade-offs.

- **Visual Console Effects**:  
  Custom line drawing, box highlighting, and color-coded feedback for matches.

- **Leaderboard System**:  
  Saves and displays top 10 player rankings, implemented with encoded storage for security.

- **Multiple Difficulty Modes**:  
  Easy, Medium, and Hard modes with varying board complexities.

- **Sound Effects**:  
  Integrated sound cues for actions like menu navigation, selection, matches, winning, and losing.

---

## How to Play
1. **Navigation**:
   - Move: `W`, `A`, `S`, `D` or arrow keys.
   - Select/Deselect: `Enter`.
   - Hint: `B`.
   - Exit: `Esc`.

2. **Objective**:
   - Match all pairs by finding a valid path between identical characters.
   - Clear the board to win.

3. **Scoring**:
   - Points are awarded based on matches and difficulty.
   - Player performance is stored in the leaderboard.

---

## How to Run
1. Open the solution (`.sln`) file in **Visual Studio 2022**.
2. Build and run the `Project.cpp` executable.
3. Ensure `Background/` and `Sound Effect/` folders are in the correct directory.
4. Play the game in the console window.
