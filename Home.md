# 🧭 Project Wiki

Welcome to the project wiki — your central guide for contributors and curious readers.  
Use the navigation below to jump to the right page.

---

## 📚 Table of Contents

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

A community-driven, open-source reimagining of the iconic Minesweeper game.  
Not another generic clone — this project evolves the classic with modern styling, accessibility, and thoughtful UX.

---

## Developer Setup

Before running the app, make sure your local environment is ready.  
See [Developer Setup](./Developer-Setup.md) for installation steps, IDE tips, and required tools.

---

## Quick Start

1. Clone the repository:

   ```bash
   git clone https://github.com/v-gajjar/Minesweeper.git
   cd Minesweeper
   ```
2. Cd into the Mindswepper

   ```bash
   cd Minesweeper
   ```

3. Install dependencies:

   ```bash
   npm ci
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the app in your browser:

   ```bash
   http://localhost:5173
   ```

### Verify a production build

Run a production-optimized build locally before deployment:

```bash
npm run build
npm run preview
```

---

## How to Play

The board contains hidden mines. Reveal all non-mine cells to win.

**Controls:**
- Reveal a cell → Left click
- Flag a cell → Right click

Difficulty presets adjust board size and mine count.
The remaining flags counter is displayed above the board.

See [[Game Rules]] for detailed instructions.

---

## Architecture

The Minesweeper app follows a modular React architecture separating game logic, UI components, and configuration.

See [[Architecture]] for a full breakdown of structure and data flow.

---

## Tech Stack

| Name                                                                  | Version | Description                                  |
| :-------------------------------------------------------------------- | :------ | :------------------------------------------- |
| [React](https://react.dev/)                                           | ^18.3.1 | UI library for building components.          |
| [Vite](https://vitejs.dev/)                                           | ^6.0.5  | Fast dev server & bundler.                   |
| [classnames](https://www.npmjs.com/package/classnames)                | ^2.5.1  | Utility for conditional classNames.          |
| [Phosphor Icons](https://www.npmjs.com/package/@phosphor-icons/react) | ^2.1.7  | Clean, modern SVG icon set for React.        |

---

## Project Structure

Representative layout (simplified):

<details>
<summary>📁 Click to expand</summary>

```
src/
├── App.css
├── App.tsx
├── assets
│   ├── Minesweeper-16-06-2025.gif
│   └── ui-flow.png
├── components
│   └── feature
│       ├── DifficultySelect/
│       ├── GameBoard/
│       ├── RemainingFlagsCounter/
│       └── ResultModal/
```

</details>

See [[File Map]] for the full structure.

---

## Development Workflow

- Create feature branches from `develop`.  
- Commit small, focused changes with clear messages.  
- Run `npm test` before submitting PRs.  
- Open a pull request with a concise description and screenshots for UI changes.

Follow the PR template and link related issues.

---

## Coding Standards

Consistent style and structure keep the project maintainable.  

- **Languages:** TypeScript, CSS Modules  
- **Formatting:** Prettier (`npm run format`)  
- **Linting:** ESLint + Stylelint  
- **Naming:**  
  - Components → `PascalCase`  
  - Files, CSS classes → `kebab-case`  
  - Interfaces → `I<Name>`  
- **Commits:** Conventional style (`feat:`, `fix:`, `refactor:`, etc.)

See [[Coding Standards]] for examples and rules.

---

## Testing

- Unit tests live under `src/tests/unit` using **Vitest** and **React Testing Library**.  
- Prefer behavior-based tests over implementation details.  
- Run all tests:

  ```bash
  npm test
  ```

See [[Testing Guide]] for patterns and utilities.

---

## Scripts

Run with `npm run <script>` (see `package.json` for full list).

| Category       | Script        | Description                      |
|----------------|---------------|----------------------------------|
| **Dev**        | dev           | Start dev server                 |
|                | build         | Type-check + production build    |
|                | preview       | Preview production build         |
| **Test**       | test          | Run all tests                    |
|                | test:watch    | Run tests in watch mode          |
| **Deploy**     | predeploy     | Build before deploy              |
|                | deploy        | Publish to GitHub Pages          |
| **Lint/Format**| lint / lint:fix | ESLint (JS/TS)                |
|                | lint:css / lint:css:fix | Stylelint (CSS/SCSS)  |
|                | format / format:check | Prettier               |
| **Checks**     | check         | Run Prettier + ESLint            |
|                | check:fix     | Run Prettier + ESLint (auto-fix) |

---

## Roadmap

### Current Priorities

1. Refactor architecture and improve separation of concerns  
2. Add comprehensive unit and e2e tests  
3. Investigate and fix long-press bug  
4. Introduce Storybook for component documentation  

---

## Contributing

We welcome contributions of all kinds: bug reports, features, docs, tests, and UX feedback.

Start here:

- [Contributing Guide](https://github.com/v-gajjar/Minesweeper/blob/develop/CONTRIBUTING.md)  
- [[Issue Labels]] for good first issues and priorities.

By participating, you agree to follow our [Code of Conduct](https://github.com/v-gajjar/Minesweeper/blob/develop/CODE_OF_CONDUCT.md).

---

## Code of Conduct

This project adheres to the Contributor Covenant v2.0.

- Be respectful, assume good intent, provide constructive feedback, and protect privacy.  
- Report incidents to vgajjarr22@gmail.com — reviewed promptly and confidentially.  
- Enforcement may include content removal, access restrictions, or bans.  

Full text: [Code of Conduct](https://github.com/v-gajjar/Minesweeper/blob/develop/CODE_OF_CONDUCT.md).

---

## FAQ

### Why another Minesweeper?

To evolve the classic game with modern styling and thoughtful UX designed to appeal to a wide range of users while providing opportunities for the community to contribute.

### Where do I report a bug?

Check [Issues](https://github.com/v-gajjar/Minesweeper/issues) before creating a new one.  
If needed, open an issue including steps to reproduce and environment details.

### How do I propose a feature?

Search [Issues](https://github.com/v-gajjar/Minesweeper/issues) first, then open one describing the problem, proposed solution, and examples.

---

## Links

- Repository: [Minesweeper](https://github.com/v-gajjar/Minesweeper)  
- Issue tracker: [Issues](https://github.com/v-gajjar/Minesweeper/issues)  
- Discussions: [Discussions](https://github.com/v-gajjar/Minesweeper/discussions)
