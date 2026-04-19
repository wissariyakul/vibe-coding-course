# Project Overview: Python Snake Game & Workspace

This project is a simple, functional Snake game built with Python's standard `turtle` library. It also serves as a general workspace containing auxiliary documentation.

## Core Components

- **`snake.py`**: The main game script. It handles the game logic, snake movement, food spawning, and scoring using the `turtle` module.
- **`README.md`**: Provides quick-start instructions and gameplay controls for the Snake game.
- **`STRC_Stock_Report.md`**: An unrelated investment report on Strategy Inc. Preferred Stock (STRC), likely stored here for reference or as part of a broader document collection.

## Building and Running

### Prerequisites
- Python 3.x
- No external dependencies are required (uses built-in `turtle`, `time`, and `random` modules).

### Commands
- **Run the Game**: 
  ```bash
  python3 snake.py
  ```
- **Linting/Syntax Check**:
  ```bash
  python3 -m py_compile snake.py
  ```

## Development Conventions

- **Graphics**: Uses the `turtle` module for a simple, cross-platform GUI.
- **Game Loop**: Employs a `while True` loop with `win.update()` and `time.sleep(delay)` to control frame rate and game speed.
- **Input Handling**: Uses `win.listen()` and `win.onkeypress()` for event-driven control (supports WASD and Arrow keys).
- **State Management**: Snake body segments are managed in a list (`segments`), and collisions are calculated using the `.distance()` method.
- **Reset Logic**: On collision with walls or self, the game pauses for 1 second, resets the snake to the center, clears segments, and resets the score.

## Workspace Notes
- The directory contains a `__pycache__` folder, indicating recent Python execution.
- Be mindful that this directory may contain non-code related documents (like `STRC_Stock_Report.md`) that are not part of the game's functional logic.
