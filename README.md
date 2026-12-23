# Tango

Tango is a single-page logic puzzle game. Fill the grid with suns and moons so that every row and column is balanced, no three matching symbols sit together, and every `=` and `×` sign is respected. Puzzles are generated in the browser, and each one has exactly one solution.

## Demo

🎮 **Live demo:** [tangoj.github.io](https://tangoj.github.io)

☀️ **Try it instantly:** An Easy 4×4 puzzle is ready on your first visit.

## Features

### 📊 Visual Elements

- A square board that scales to fit the screen, with `=` and `×` signs placed between the two cells they refer to.
- Shaded clue cells that can't be changed, and dashed outlines on cells filled by a hint.
- Red outlines on cells that break a rule, shown after a short pause.
- Live counters for time, moves, and the percentage of the board filled.
- Light and dark themes that follow your system setting.
- A half-sun, half-moon icon used as both favicon and logo.

### 🎮 Interactive Features

- **Three difficulty levels:** Easy 4×4, Medium 6×6, and Hard 8×8.
- **Undo:** Step back through up to 200 changes.
- **Reset:** Clears your entries but keeps clues and hinted cells. The timer and move count continue, and Undo brings your entries back.
- **Hint:** Corrects a wrong cell first, or fills an empty one if there are no mistakes. Each hint counts as a move.
- **Check:** Outlines broken rules, or tells you how many cells are left.
- **Automatic win detection:** The game ends as soon as the board is filled correctly.
- **Optional player name:** Enter up to 20 characters at the top of the page or on the win screen. If left blank, scores appear under "Player".
- **Leaderboard:** Shows the 10 best results for each difficulty, sorted by time and then by moves. Hints used are shown too.

### 🌐 Languages

The interface is available in **English**.

### 💾 State Persistence

All data stays in the browser's local storage:

| Key | Contents |
|-----|----------|
| `tangoGameState` | Current puzzle, entries, undo history, moves, and time |
| `tangoLeaderboard` | Scores for all difficulties |
| `tangoPlayerName` | Player name |

A puzzle in progress is restored after a page refresh. The timer pauses while the tab is hidden.

### 📱 Responsive Design

- **Desktop:** A centered layout up to 720 px wide.
- **Mobile portrait:** Tighter spacing and smaller controls leave more room for the board.
- **Short screens:** The board keeps a usable minimum size, and the page scrolls when needed.

Animations are turned off when the system is set to reduce motion.

### ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Arrow keys` | Move between cells |
| `S` | Place a sun |
| `M` | Place a moon |
| `Delete` / `Backspace` | Clear the cell |
| `Enter` / `Space` | Cycle the cell: empty, sun, moon |
| `Ctrl+Z` / `Cmd+Z` | Undo |
| `Esc` | Close the open dialog |

The arrow, letter, and delete keys work when a cell is focused. Use `Tab` to reach the board and buttons.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/tangoj/tangoj.github.io.git
   ```
2. Open `index.html` in a modern browser.

You don't need a build step, any packages, or a server. Everything is in a single file.

## Usage

1. Enter your name if you want it on the leaderboard.
2. Choose a difficulty.
3. Click or tap a cell to cycle through empty, sun, and moon. Right-click cycles backward.
4. Use **Check**, **Hint**, or **Undo** if you get stuck.
5. Fill the board correctly to save your score, then select **Play again**.

### Rules

- Each cell contains either a sun ☀️ or a moon 🌙.
- No more than two matching symbols may be next to each other, across or down.
- Each row and column has an equal number of suns and moons.
- `=` between two cells means they match.
- `×` between two cells means they differ.

### Difficulty Levels

| Level | Grid | `=` and `×` signs | Starting clues |
|-------|------|-------------------|----------------|
| Easy | 4×4 | 4 | At least 5 |
| Medium | 6×6 | 9 | At least 10 |
| Hard | 8×8 | 14 | At least 20 |

### Puzzle Generation

The game first creates a complete, valid board and places the signs at random. It then removes clues one at a time, keeping each removal only if the puzzle still has a single solution.

## Limitations

- **Local leaderboard:** Scores are stored in each browser and aren't shared between devices or players.
- **Browser data:** Clearing site data deletes scores, the saved puzzle, and the player name.
- **One saved puzzle:** Starting a new game or changing the difficulty replaces the current puzzle.
- **Modern browser required:** The game relies on the `<dialog>` element and CSS container query units.

## Technologies

- **HTML5 and inline SVG** for the layout, dialogs, favicon, and logo
- **CSS Grid, Flexbox, container query units, and custom properties** for the scaling board and themes
- **Vanilla JavaScript** for puzzle generation, solving, rule checking, and the interface
- **Local Storage API** for the saved game, scores, and player name

## License

MIT
