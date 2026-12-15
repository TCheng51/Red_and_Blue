# Copilot instructions

## Commands

- Run the validator checks from the repository root with `node tests/validator-test.js`.
- The test file is a standalone script with no test-runner or per-test filter; run the whole file to check it.
- There is no build or lint command. To preview the game, run `python -m http.server 8000` from the repository root and open `http://localhost:8000`.

## Architecture

- This is a dependency-free browser game. `index.html` provides the page structure and stable element IDs; `css/style.css` styles it; `js/main.js` owns game logic, rendering, input, and UI updates.
- `main.js` is a classic script with shared top-level state in `gameState`. It initializes on the window `load` event, then generates and renders the first puzzle. Keep DOM IDs used by the script in sync with `index.html`.
- A board is a square array of cells encoded as `0` (empty), `1` (red), and `2` (blue). `checkViolations` validates triplets, equal red/blue counts on completed lines, and uniqueness of completed rows and columns. `generateCompleteGrid` uses randomized backtracking to build a valid solution; `generatePuzzle` hides cells according to the selected difficulty.
- Rendering and interaction are coupled through the shared state: input handlers update the grid and move history, `updateGame` recalculates violations and solved state, and `renderGrid` reflects the state in the DOM. Keep keyboard behavior, cell ARIA attributes, and the `sr-live` announcements consistent when changing interaction flows.
- `translations` in `js/main.js` contains the English, Traditional Chinese, and Simplified Chinese UI strings. Add or update UI copy in all three language packs.
- Language preference and game statistics are stored in browser `localStorage`; storage access is guarded and the game remains usable when storage is unavailable.

## Conventions and test scope

- Keep the game rules consistent across validation, generation, visible instructions, and hints. Supported board sizes are 4, 6, 8, and 10; difficulty controls the fraction of cells hidden.
- `tests/validator-test.js` runs directly under Node and contains its own standalone `checkViolations` implementation rather than importing `main.js`. When changing validator behavior, update this test implementation and its cases to match.
- There is no package manifest or automated browser test suite. For changes to DOM behavior or styling, use the local HTTP server to verify the page in a browser.
