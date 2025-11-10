Welcome to the project wiki. This is the central guide for contributors and curious readers. Use the navigation below to jump to the right page.

Table of Contents

- [Project Overview](#project-overview)
- [Developer Setup](#developer-setup)
- [Quick Start](#quick-start)
- [How to Play](#how-to-play)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Scripts](#scripts)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Code of Conduct](#code-of-conduct)
- [FAQ](#faq)
- [Links](#links)

---

## Project Overview

A community-driven, open-source reimagining of the iconic Minesweeper game. Not another generic, copycat clone; We're evolving the game with modern styling and thoughtful UX for a variety of users. 

---

## Developer Setup

Before running the app, make sure your local environment is ready.  
See [Developer Setup](./Developer-Setup.md) for installation steps, IDE tips, and required tools.

---
## Quick Start

1. Clone the repository

```bash
git clone https://github.com/v-gajjar/Minesweeper.git
```

2. Cd into the directory
```bash
cd Minesweeper
```

3. Install dependencies

```bash
npm install
```

4. Start the dev server

```bash 
npm run dev
```

5. Open the app:

```bash
http://localhost:5173
```

6. Run tests

```bash
npm test
```

### Verify a production build

Run a production-optimized build locally to verify everything works before deployment.

1. Build the app

```bash
npm run build
```

2. Preview the production build locally

```bash
npm run preview
```

---

## How to Play

The board contains hidden mines. Reveal all non‑mine cells to win.

Default controls:

- Reveal a cell: Left click 
- Flag a cell: Right click 

Difficulty presets adjust board size and mine count. the remaining flags count is shown above the board

For full rules and tips, see: [[Game Rules]].

---

## Architecture

The Minesweeper app follows a modular React architecture with clear separation between game logic, UI components, and configuration.  
You can explore a detailed breakdown of the structure, data flow, and component interactions in the wiki:

See: [[Architecture]] for a detailed breakdown of structure and data flow.

---

## Tech Stack

| Name                                                                  | Version | Description                                                 |
| :-------------------------------------------------------------------- | :------ | :---------------------------------------------------------- |
| [React](https://react.dev/)                                           | ^18.3.1 | UI library for building components.                         |
| [Vite](https://vitejs.dev/)                                           | ^6.0.5  | Fast dev server & bundler.                                  |
| [classnames](https://www.npmjs.com/package/classnames)                | ^2.5.1  | Utility for conditional classNames.                         |
| [Phosphor Icons](https://www.npmjs.com/package/@phosphor-icons/react) | ^2.1.7  | Clean, modern SVG icon set for React.                                |

---

## Project Structure

Representative layout (simplified):
<details>
<summary>📁 Click to expand project file structure</summary>

```
src/
├── App.css
├── App.tsx
├── assets
│   ├── Minesweeper-16-06-2025.gif
│   └── ui-flow.png
├── components
│   └── feature
│       ├── DifficultySelect
│       │   ├── DifficultySelect.interfaces.ts
│       │   └── DifficultySelect.tsx
│       ├── GameBoard
│       │   ├── Cell
│       │   │   ├── Cell.interfaces.ts
│       │   │   ├── Cell.module.css
│       │   │   └── Cell.tsx
│       │   ├── GameBoard.interfaces.ts
│       │   ├── GameBoard.module.css
│       │   └── GameBoard.tsx
│       ├── RemainingFlagsCounter
│       │   ├── RemainingFlagsCounter.interface.ts
│       │   ├── RemainingFlagsCounter.module.css
│       │   └── RemainingFlagsCounter.tsx
│       └── ResultModal
│           ├── ResultModal.interface.ts
│           ├── ResultModal.module.css
│           └── ResultModal.tsx
```

</details>

See: [[File Map]] for an expanded, up‑to‑date tree.

---

## Development Workflow

- Please make sure develop is up to date and create a branch off it.
- Commit small, focused changes with clear messages.
- Run npm test and ensure all tests pass.
- Open a pull request with a concise description and screenshots if UI changes.

Follow the PR template and link related issues.

### Testing

- Unit tests live under src/tests/unit using Vitest and Testing Library.
- Prefer testing behavior over implementation details.

### Guides:

- [[Testing Guide]] for common patterns and utilities.

---

## Scripts

Run with `npm run <script>` (see package.json for full list).

| Category       | Script        | Description                               |
|----------------|---------------|-------------------------------------------|
| **Dev**        | dev           | Start dev server                          |
|                | build         | Type-check + production build             |
|                | preview       | Preview production build                  |
| **Test**       | test          | Run all tests once                        |
|                | test:watch    | Run tests in watch mode                   |
| **Deploy**     | predeploy     | Build before deploy                       |
|                | deploy        | Publish to GitHub Pages                   |
| **Lint/Format**| lint / lint:fix       | ESLint (JS/TS)                  |
|                | lint:css / lint:css:fix | Stylelint (CSS/SCSS)          |
|                | format / format:check | Prettier                           |
| **Checks**     | check         | Run Prettier + ESLint                     |
|                | check:fix     | Run Prettier + ESLint (auto-fix)          |

---

## Roadmap

### Current priorities (to be updated once these have been met)

1. Refactoring the existing codebase; improve separation of concerns, reduce over-engineering, better meet React best practises and create a scalable, maintainable and well organised architecture
   - breaking up App.tsx
   - improvements to components
   - replace normalise CSS so rules use consistent capitalisation

2. Write (or re-write) unit tests using Vitest and React-Testing-Library
3. Write end to end (e2e) tests using Playwrite
4. If tests reveal enough clues regarding the longpress bug then fix this
5. If tests do not help to reveal clues regarding the longpress bug then use BrowserStack to find the issue
6. If necessary (to help fix the longpress bug) then refactor the state management to introduce centralised state management (using Context, useReducer or Zustand)
7. Add Storybook for documenting existing components
8. Fix up the keyboard navigation for the Board (not working for flagging)
9. Add Radix Primitives Dialog into the ResultModal implementation (for improved accessibility and keyboard navigation support
10. Create a GameScreen to replace the current screen
11. Add a HomeScreen:
    - Add a Rules Modal
    - Add a "Play now" which goes to GameScreen
    - Add a Settings Modal
    - Move the DifficultySelect from GameScreen and into SettingsModal
    - Into Radix Primitives Select into the DifficultySelect to replace the html5 select

12. refactor the layout on GameScreen
    - Create a mini dashboard above the Board
    - Remaining Flags Counter positioned to left of dashboard
    - Add a Timer, positioned to right of dashboard
    - Add a restart icon, positioned in middle of dashboard

At this point it should be then decided what features should be next prioritised




The live list is tracked here: [[Roadmap]].

---

## Contributing

We welcome contributions of all kinds: bug reports, features, docs, tests, and UX feedback.

Start here:

- [Contributing Guide](https://github.com/v-gajjar/Minesweeper/blob/develop/CONTRIBUTING.md) for setup, branch naming, commit style, and PR checklist.
- [[Issue Labels]] to find good first issues and priorities.

By participating, you agree to follow our [Code of Conduct](https://github.com/v-gajjar/Minesweeper/blob/develop/CODE_OF_CONDUCT.md).

---
 
## Code of Conduct

This project adheres to the Contributor Covenant v2.0. Our intent is to ensure a welcoming, harassment‑free environment for all participants.

- Summary: Be respectful, assume good intent, provide constructive feedback, and protect privacy.
- Reporting: Email incidents to vgajjarr22@gmail.com. Reports are reviewed promptly and confidentially.
- Enforcement: Community leaders may remove content, restrict access, or apply bans per severity and history.
- Full text: [Code of Conduct](https://github.com/v-gajjar/Minesweeper/blob/develop/CODE_OF_CONDUCT.md).

---

## FAQ


## Why another Minesweeper?

To evolve the classic game with modern styling and thoughtful UX designed to appeal to a wide range of users while providing opportunities for the community to contribute.

---

## Where do I report a bug?

Before creating a new issue, please check the existing [Issues](https://github.com/v-gajjar/Minesweeper/issues) to avoid duplicates.  
If you don’t find anything that matches, open a new issue including:

- Clear steps to reproduce  
- Your environment details (browser, OS, etc.)

For more details, see the [Contributing Guide](https://github.com/v-gajjar/Minesweeper/blob/develop/CONTRIBUTING.md).

---

## How do I propose a feature?

Check for existing requests first in [Issues](https://github.com/v-gajjar/Minesweeper/issues).  
If your idea hasn’t been logged, open a new issue describing:

- The problem or enhancement opportunity  
- The proposed solution or desired behavior  
- Any supporting examples or references  

See the [Contributing Guide](https://github.com/v-gajjar/Minesweeper/blob/develop/CONTRIBUTING.md) for submission details.


Links

- Repository: [Minesweeper](https://github.com/v-gajjar/Minesweeper)
- Issue tracker: [Issues](https://github.com/v-gajjar/Minesweeper/issues)
- Discussions: [Discussions](https://github.com/v-gajjar/Minesweeper/discussions) 