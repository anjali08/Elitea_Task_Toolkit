# Elitea_Task_Toolkit

A small Node.js command-line quiz application for practicing JavaScript, Node.js, and general programming concepts.

## Overview

This repository contains a terminal-based quiz game located in `test-app/`. The app loads multiple-choice questions from a local JSON file, lets the user choose a category and question count, then walks through the quiz interactively with colored terminal output and a final score summary.

The project is intentionally lightweight and uses only built-in Node.js modules—no external npm dependencies are required.

## Features

- Interactive CLI quiz with numbered answer selection
- Multiple quiz categories:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Selectable quiz length: all questions, 3 questions, or 5 questions
- Randomized question order per run
- Score tracking and percentage-based results
- Review of missed questions with correct answers
- Colorized terminal output using ANSI escape codes
- Built with ES modules and modern Node.js APIs

## Technology Stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js 18+ |
| Language | JavaScript (ES modules) |
| CLI/Input | Built-in `readline` module |
| File Access | `node:fs/promises`, `node:path`, `node:url` |
| Testing | Node.js built-in test runner script (`node --test`) |
| Styling | ANSI escape codes for terminal colors |

## Project Structure

```text
.
├── README.md
└── test-app/
    ├── package.json
    ├── index.js
    ├── data/
    │   └── questions.json
    └── src/
        ├── colors.js
        ├── input.js
        └── quiz.js
```

### Key files

- `test-app/index.js` — Application entry point and main quiz flow
- `test-app/data/questions.json` — Quiz categories and question bank
- `test-app/src/quiz.js` — Quiz logic, scoring, and results rendering
- `test-app/src/input.js` — User input helpers built on `readline`
- `test-app/src/colors.js` — Terminal color utilities

## Prerequisites

- Node.js **18.0.0 or newer**
- npm (bundled with Node.js)

## Installation & Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/anjali08/Elitea_Task_Toolkit.git
   cd Elitea_Task_Toolkit
   ```

2. Move into the application directory:

   ```bash
   cd test-app
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

   > The project does not currently declare any external dependencies, but running `npm install` will create a local lockfile and prepare the package for standard npm workflows.

## Configuration

No environment variables or external service configuration are required. All quiz data is stored locally in `test-app/data/questions.json`.

## Usage

### Run the quiz

From inside `test-app/`:

```bash
npm start
```

Or run directly with Node.js:

```bash
node index.js
```

### What happens at runtime

1. The app clears the terminal and shows a welcome banner.
2. You select a category.
3. You choose how many questions to answer.
4. Questions are displayed one at a time with numbered choices.
5. Your score is shown at the end, along with any incorrect answers for review.
6. You can choose to play again.

## Environment Variables

No environment variables are currently used.

## Build & Deployment

There is no build step. The application runs directly with Node.js.

### Local execution

```bash
cd test-app
npm start
```

### Packaging / deployment notes

- This is a local CLI application rather than a web service.
- To distribute it, publish the `test-app/` package or wrap it in a global npm package entry point.
- Ensure the target machine has Node.js 18+ installed.

## Testing

The package.json defines a test script:

```bash
npm test
```

This runs Node.js’s built-in test runner (`node --test`). No test files are currently present in the repository, so the command may exit without executing any tests until test files are added.

## Scripts & Automation

From `test-app/package.json`:

| Script | Command | Purpose |
| --- | --- | --- |
| `start` | `node index.js` | Launches the quiz application |
| `test` | `node --test` | Runs Node.js built-in tests |

## Contributing

If you want to extend the quiz, useful improvements include:

- Adding more question categories to `data/questions.json`
- Adding automated tests for quiz scoring and input handling
- Persisting high scores or user progress
- Adding difficulty levels or timers
- Packaging the app for global installation

### Suggested workflow

1. Create a feature branch.
2. Make focused changes.
3. Verify the app still runs with `npm start`.
4. Add or update tests where applicable.
5. Open a pull request with a clear summary.

## License

The package metadata in `test-app/package.json` declares the project under the **MIT License**.

## Additional Notes

- The quiz questions are shuffled on each run.
- Answers are checked using zero-based indexing internally, while the UI presents one-based choices.
- Terminal colors rely on ANSI escape sequences and should work in most modern terminals.
- If you add new questions, keep the `answer` field aligned with the index of the correct entry in `options`.
