The Minesweeper project is built with a modular architecture designed for clarity, testability, and scalability.  
This page provides an overview of the core structure, component relationships, and data flow across the application.

---

## System Overview

![Architecture Diagram](path/to/image.png)

This diagram illustrates the overall system layout, including the main modules, feature boundaries, and communication patterns.

---

## Core Structure

| Layer | Description |
|-------|--------------|
| **UI Components**    | Presentational React components responsible for rendering the game interface, timer, and counters. |
| **Feature Logic** | Encapsulates specific game features such as cell interaction, mine placement, and win/loss conditions. Each feature is isolated under `src/components/feature/`. |
| **Hooks** | Custom React hooks handle game state, timing, and board logic (e.g., `useGameBoard`, `useGameTimer`). Hooks manage side effects and expose reusable behavior across components. |
| **Types** | Shared TypeScript types define consistent data contracts (`CellData`, `BoardData`, `Coordinate`, etc.) used across the app. |
| **Utils** | Pure utility functions supporting operations like random mine generation, adjacency checks, and coordinate mapping. These are testable and side-effect-free. |
| **Tests** | Unit and integration tests written with Vitest ensure stable gameplay logic and prevent regressions across key modules. |

---

## Component Relationships

- `App.tsx` acts as the root entry point, connecting all features (flag counter, timer, and game board).  
- `GameBoard` handles the layout of cells and receives input from the player.  
- `Cell` manages individual cell state and delegates click or flag actions upward.  
- `RemainingFlagsCounter` and `GameTimer` track progress and game status independently but share state through centralized hooks.  
- `Win` and `Loss` components display end-game conditions and reset options.  

---

## Data Flow

1. **Initialization**  
   When the game loads, a blank board is rendered. Mines are not placed until the first user click to ensure fairness.  

2. **Interaction**  
   Left-clicks open cells, right-clicks toggle flags. Events propagate through the board to update the relevant cell and surrounding logic.  

3. **State Management**  
   The board state (open/closed/flagged/mine) is maintained locally within the `useGameBoard` hook and propagated to child components.  

4. **Win/Loss Evaluation**  
   After each action, the board is evaluated to check for victory (all non-mine cells revealed) or loss (mine clicked).  

5. **Rendering**  
   React efficiently re-renders only affected cells and UI components, ensuring smooth updates even on large boards.  

---

## Testing and Reliability

- **Unit Tests:** Validate core logic for mine placement, cell reveals, and flag interactions.  
- **Integration Tests:** Simulate user actions across the full game flow.  
- **Type Safety:** TypeScript enforces correctness at compile time.  

---

## Design Goals

- **Clarity:** Components and features are organized by responsibility, not size.  
- **Isolation:** Logic and UI are separated to simplify debugging and testing.  
- **Extensibility:** The structure supports future additions (difficulty modes, themes, accessibility).  
- **Fairness:** Core rules guarantee no mines are placed until the first click.  

---