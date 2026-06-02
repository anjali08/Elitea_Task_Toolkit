# Quiz CLI

An interactive command-line quiz game built with Node.js. The app lets users choose a category, answer multiple-choice questions, and review their results at the end of each run.

## Features

- Interactive terminal-based quiz experience
- Multiple question categories:
  - JavaScript Basics
  - Node.js Fundamentals
  - General Programming
- Randomized question order for each quiz session
- Progress indicator and score summary
- Instant answer feedback with explanations
- Lightweight, dependency-free implementation using only Node.js built-ins

## Tech Stack

- Node.js >= 18
- ES Modules
- Built-in `readline` for terminal input
- Built-in `fs/promises` for loading quiz data
- JSON for question storage

## Project Structure

```text
README.md

test-app/
├── package.json
├── index.js
├── data/
│   └── questions.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

## Prerequisites

- Node.js 18 or later
- npm (bundled with Node.js)

## Installation

Clone the repository and install dependencies from the application directory:

```bash
git clone <repository-url>
cd Elitea_Task_Toolkit/test-app
npm install
```

> The project currently has no external npm dependencies, but running `npm install` will prepare the local project environment and generate a lockfile if needed.

## How to Run

Start the quiz application from the `test-app` directory:

```bash
npm start
```

You can also run it directly:

```bash
node index.js
```

## Usage

1. Launch the app.
2. Choose a quiz category.
3. Select how many questions to answer.
4. Enter the number of your answer for each question.
5. Review your score and explanations.
6. Choose whether to play again.

## Data Source

Quiz questions are stored in `test-app/data/questions.json`. Each category contains:

- A display name
- A list of multiple-choice questions
- The index of the correct answer
- An optional explanation shown after each answer

## Testing

A test script is configured in `test-app/package.json`:

```bash
npm test
```

At the moment, no automated test files are included in the repository.

## Build

No build step is required. The app runs directly with Node.js.

## Contributing

Contributions are welcome. If you want to improve the quiz content or add features, please open an issue or submit a pull request.

## License

This project is licensed under the MIT License.
