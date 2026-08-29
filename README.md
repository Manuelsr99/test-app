# quiz-cli

## Overview

`quiz-cli` is an interactive command-line quiz game for learning JavaScript.  
It runs in Node.js, loads questions from a local JSON file, and guides the user through a quiz flow that includes:

- choosing a question category
- selecting how many questions to answer
- answering randomized questions
- viewing a final score and review of incorrect answers
- replaying the quiz

The project uses ES modules and only built-in Node.js APIs; there are no external runtime dependencies.

## Key Features

- Interactive CLI quiz experience
- Category selection from a built-in question bank
- User-selected question count
- Randomized question order and answer order
- Score tracking and progress display
- Results summary at the end of the quiz
- Review of incorrect answers
- Optional explanations for answers
- Replay prompt after finishing a round
- ANSI color styling without external libraries

## Technologies

- **Runtime:** Node.js `>=18.0.0`
- **Language:** JavaScript
- **Module system:** ES modules (`type: module`)
- **Node APIs used:** `readline`, built-in test runner (`node --test`), file/JSON loading
- **Data format:** JSON
- **Dependencies:** none external
- **License:** MIT

## Project Structure

```text
.
├── index.js
├── data/
│   └── questions.json
├── src/
│   ├── quiz.js
│   ├── input.js
│   └── colors.js
├── package.json
└── README.md
```

### Important files and directories

- **`index.js`**  
  Application entry point. Loads quiz data, starts the CLI flow, and handles the overall game loop.

- **`src/quiz.js`**  
  Core quiz logic:
  - shuffling questions
  - tracking progress and score
  - showing results
  - reviewing incorrect answers
  - handling optional explanations

- **`src/input.js`**  
  Readline-based helpers for interactive terminal input:
  - creating the interface
  - prompting the user
  - selecting options
  - confirming choices
  - waiting for Enter

- **`src/colors.js`**  
  ANSI color and style helpers used to format terminal output.

- **`data/questions.json`**  
  Quiz content organized by category. The observed categories are:
  - `javascript` — JavaScript Basics
  - `nodejs` — Node.js Fundamentals
  - `general` — General Programming

  Each question includes:
  - `question`
  - `options`
  - `answer`
  - `explanation`

- **`package.json`**  
  Defines the project metadata, module type, Node version requirement, and npm scripts.

## Requirements

- **Node.js 18 or newer**
- A terminal capable of running interactive CLI applications
- `npm` (included with Node.js) if you want to use the provided scripts

## Installation

Clone the repository:

```bash
git clone https://github.com/Manuelsr99/test-app.git
cd test-app
```

No external packages need to be installed because the project does not use third-party dependencies.

## Usage

### Start the quiz

Using the npm script:

```bash
npm start
```

Or directly with Node.js:

```bash
node index.js
```

### What to expect

When started, the app will:

1. display a banner
2. let you choose a quiz category
3. ask how many questions you want
4. present the quiz questions one by one
5. show your score and results
6. review incorrect answers
7. optionally show explanations
8. ask whether you want to play again

## Scripts

The repository defines the following scripts:

```bash
npm start
```

Runs the quiz application:

```bash
node index.js
```

```bash
npm test
```

Runs Node.js’s built-in test runner:

```bash
node --test
```

## Testing

The project is configured to use the built-in Node.js test runner:

```bash
npm test
```

or:

```bash
node --test
```

Note: no test files were present in the inspected repository snapshot, so the test command may report that no tests were found until tests are added.

## Quiz Data

Quiz content lives in `data/questions.json`.

To extend the quiz, add or update questions in that file using the existing structure for:

- category name
- question text
- answer choices
- correct answer
- explanation

## License

This project is licensed under the **MIT License**.
