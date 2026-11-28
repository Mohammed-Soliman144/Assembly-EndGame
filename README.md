# Assembly: Endgame

A programming-themed word-guessing game built with React and TypeScript. Guess the hidden word before running out of attempts, and keep the programming languages safe from Assembly!

![Project ScreenShot](/src/images/link-preview-screenshot.png)

## Live Demo

[Play Assembly: Endgame](https://mohammed-soliman144.github.io/Assembly-EndGame/)

## Overview

Assembly: Endgame is an interactive word-guessing game inspired by Hangman. Players attempt to uncover a randomly selected word by guessing individual letters. Every incorrect guess eliminates one programming language from the board, bringing Assembly closer to taking over the programming world.

The objective is simple: guess the complete word within eight incorrect attempts to win the game.

## Features

- **Random Word Generation:** Selects a random word for each new game.
- **Interactive Alphabet:** Guess letters using an on-screen A–Z keyboard.
- **Dynamic Game State:** Tracks guessed letters, correct guesses, and incorrect attempts.
- **Programming Language Elimination:** Removes a programming language from the board after each incorrect guess.
- **Win and Loss Conditions:** Detects game completion and displays appropriate feedback.
- **Visual Feedback:** Highlights correct and incorrect guesses with distinct styles.
- **Celebration Effects:** Displays a confetti animation when the player wins.
- **Automatic Game Reset:** Starts a fresh round after the result is displayed.
- **Responsive Layout:** Adapts the interface to different screen sizes.
- **Accessibility Considerations:** Uses semantic HTML, ARIA attributes, live regions, and screen-reader-only content to communicate game updates.

## Technologies Used

| Technology | Purpose |
|---|---|
| React 19 | Component-based UI development |
| TypeScript | Static typing and safer development |
| Vite | Development server and production build |
| HTML5 | Semantic application structure |
| CSS3 | Styling and responsive layouts |
| clsx | Conditional CSS class management |
| nanoid | Unique identifier generation |
| react-confetti | Winning celebration animation |
| react-use | Window size tracking |

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Node.js (LTS recommended)
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Mohammed-Soliman144/Assembly-EndGame.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Assembly-EndGame
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL provided by Vite in your browser.

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Runs TypeScript checks and creates a production build |
| `npm run lint` | Runs ESLint |
| `npm run preview` | Previews the production build locally |
| `npm run deploy` | Deploys the production build to GitHub Pages |

## Learning Objectives

This project provides practical experience with:

- Managing application state using React Hooks.
- Working with `useState`, `useEffect`, `useRef`, and `useMemo`.
- Deriving values from existing state instead of maintaining unnecessary state.
- Implementing conditional rendering and dynamic CSS classes.
- Handling user interactions and updating the UI reactively.
- Using TypeScript to define types and improve code reliability.
- Integrating third-party React libraries.
- Building responsive and accessible user interfaces.

## Author

**Muhammed Soliman**

- **GitHub:** [@Mohammed-Soliman144](https://github.com/Mohammed-Soliman144)
- **LinkedIn:** [Muhammad Soliman](https://www.linkedin.com/in/muhammad-soliman144/)
- **Portfolio:** [Muhammed Soliman – Frontend Developer](https://muhammed-soliman-portfolio.vercel.app/)

---

If you enjoyed the project, consider giving the repository a ⭐.

