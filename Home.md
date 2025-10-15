
Minesweeper Wiki

Welcome to the project wiki. This is the central guide for contributors and curious readers. Use the navigation below to jump to the right page.

Table of Contents

- [Project Overview](#project-overview)
- [Quick Start](#quick-start)
- [How to Play](#how-to-play)
- [Architecture & Tech Stack](#architecture--tech-stack)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Testing](#testing)
- [Accessibility & UX](#accessibility--ux)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Code of Conduct](#code-of-conduct)
- [FAQ](#faq)
- [Links](#links)

---

## Project Overview

A modern, open‑source reimagining of the classic Minesweeper focused on clean UX, strong test coverage, and approachable code for learning React and TypeScript. The game supports multiple difficulty levels, keyboard navigation, a timer, and a flags‑remaining counter.

**Goals:**

- Deliver a polished browser game with responsive layout and dark mode.
- Showcase maintainable React patterns (components, hooks, state management).
- Include meaningful tests and developer tooling for easy contribution.

---

## Quick Start

1. Clone the repository

```bash
git clone https://github.com/v-gajjar/Minesweeper.git
cd Minesweeper
```

2. Install dependencies

```bash
npm install
```

3. Start the dev server

```bash 
npm run dev
```

4. Open the app at http://localhost:5173

5. Run tests

```bash
npm test
```

6. Verify a production build

```bash
npm run build
```

---

## How to Play

The board contains hidden mines. Reveal all non‑mine cells to win.

Default controls:

- Reveal a cell: Left click or press Enter/Space when focused.
- Flag a cell: Right click or use the keyboard binding shown in the UI.
- Reset game: Use the on‑screen control or refresh.

Difficulty presets adjust board size and mine count. The header shows remaining flags and an active timer.

For full rules and tips, see: [[Game Rules]].

---

## Architecture & Tech Stack

**Framework:** React  
**Language:** TypeScript  
**Bundler/Dev Server:** Vite  
**Tests:** Vitest + @testing-library/react  
**Linting/Formatting:** ESLint, Prettier  

**Key patterns:**

- Feature‑oriented folders under src/components/feature/* (e.g., GameBoard, GameTimer, GameDifficultySelector).
- Hooks for UI behavior (e.g., timers, keyboard interactions).
- Utility modules for pure game logic (board generation, mine placement, updates).

More details: [[Architecture]].

Project Structure

Representative layout (simplified):
<details>
<summary>📁 Click to expand project file structure</summary>

```plaintext
src/
  components/
    feature/
      GameBoard/
        Board.tsx
        Cell/
          Cell.tsx
      RemainingFlagsCounter/
        RemainingFlagsCounter.tsx
      GameTimer/
        GameTimer.tsx
        useGameTimer.ts
      GameDifficultySelector/
        GameDifficultySelector.tsx
  minesweeperUtils/
    getBoard.ts
    updateBoard.ts
    getMineLocations.ts
  tests/
    unit/
      ...
```

</details>

See: [[File Map]] for an expanded, up‑to‑date tree.

--

## Development Workflow

- Create a feature branch from main.
- Commit small, focused changes with clear messages.
- Run npm test and ensure all tests pass.
- Open a pull request with a concise description and screenshots if UI changes.

Follow the PR template and link related issues.

### CI expectations:

- Lint, type‑check, and unit tests must pass.
- New UI behavior should include test coverage where practical.

### Testing

- Unit tests live under src/tests/unit using Vitest and Testing Library.
- Prefer testing behavior over implementation details.
- For async/timer behavior, use Vitest fake timers and advance time deterministically.

### Guides:

- [[Testing Guide]] for common patterns and utilities.

Accessibility & UX

- Keyboard navigation for board cells and controls.
- Sufficient color contrast in both light and dark themes.
- ARIA attributes on interactive elements (e.g., cells and counters).

See: [[Accessibility Checklist]].

---

## Roadmap

Planned improvements include:

- Additional difficulty presets and custom board sizes.
- Polished dark mode and theming options.
- Sound effects and animations.
- Expanded keyboard shortcuts and mobile gestures.
- Performance and bundle size tuning.

The live list is tracked here: [[Roadmap]].

---

## Contributing

We welcome contributions of all kinds: bug reports, features, docs, tests, and UX feedback.

Start here:

[[Contributing Guide]] for setup, branch naming, commit style, and PR checklist.

[[Issue Labels]] to find good first issues and priorities.

By participating, you agree to follow our Code of Conduct.

---
 
## Code of Conduct

This project adheres to the Contributor Covenant v2.0. Our intent is to ensure a welcoming, harassment‑free environment for all participants.

- Summary: Be respectful, assume good intent, provide constructive feedback, and protect privacy.
- Reporting: Email incidents to vgajjarr22@gmail.com. Reports are reviewed promptly and confidentially.
- Enforcement: Community leaders may remove content, restrict access, or apply bans per severity and history.
- Full text: [[Code of Conduct]].

---

## FAQ

Why another Minesweeper?
To provide a clean learning reference for React/TypeScript with a real game, strong tests, and modern tooling.

Where do I report a bug?
Open an issue in GitHub with steps to reproduce and environment details. See [[Contributing Guide]].

How do I propose a feature?
Start a discussion or open a feature request issue. Include the user problem, acceptance criteria, and any mockups.

Links

- Repository: [Minesweeper](https://github.com/v-gajjar/Minesweeper)
- Issue tracker: [Issues](https://github.com/v-gajjar/Minesweeper/issues)
- Discussions: [Discussions](https://github.com/v-gajjar/Minesweeper/discussions) 