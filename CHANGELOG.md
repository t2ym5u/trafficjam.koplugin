# Changelog

All notable changes to this project will be documented in this file.

## [1.2.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.2.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) now reach the parking bay lines and the vehicle outlines. Thin
  grid lines draw exactly as before.

## [1.2.0] - 2026-12-09

### Added
- Records (menu → Records): levels solved, best time per difficulty and
  the streak of days with a level solved, without a hint or the solution.
- The Dashboard marks the Daily Challenge done once today's level is
  solved, rather than as soon as it is opened.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.1.9] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.1.8] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.1.7] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.1.6] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.1.5] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.1.4] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.1.3] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.1.2] - 2026-11-18

### Fixed
- Tapping a vehicle shows the selection and the dots for the squares it
  can reach at once, so a vehicle can be moved one square at a time by
  tapping a dot. A swipe still sends it all the way.

## [1.1.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.1.0] - 2026-11-04

### Added
- Levels solved in the optimal number of moves now get a star: the *Level* list shows ★
  for a level solved in its optimal number of moves without a hint, ✓ for any other solve,
  and the *Difficulty* menu shows "Solved: x/y · minimum: z". A later
  solve in the optimal number of moves turns a ✓ into a ★; a slower one never takes a
  ★ away. Levels solved before this version keep their ✓.
- A win that used a hint (even one only shown, not played) now says so
  instead of claiming the optimum: hints follow an optimal solution, so they
  don't earn the star.

## [1.0.5] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.0.4] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.
- Uses less memory: the level bank loads when the game opens and is freed
  when it closes.

## [1.0.3] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-11-02

### Added
- First release: a sliding-block car puzzle on a 6×6 car park. Get the
  black car out through the exit by sliding cars and trucks along their
  lanes.
- 2400 original levels, 600 per difficulty, graded by their optimal number
  of moves: Beginner (3–8), Intermediate (9–17), Advanced (18–29) and
  Expert (30–50). Every level is checked to be solvable in exactly its
  stated optimum.
- Tap to select and tap a square to slide, or swipe a vehicle to slide it
  all the way.
- Moves counter against the optimum, Undo, Restart, timer and auto-save.
- Hint (two taps: mark the vehicle and its destination, then play it), always
  along an optimal solution from the current position.
- Show solution: step through an optimal solution, forwards and back.
- "New game" opens the next unsolved level; a level picker and solved
  counts per difficulty; a Daily Challenge.
