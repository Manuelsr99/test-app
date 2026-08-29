# quiz-cli

An interactive command-line quiz game for learning JavaScript, Node.js, and general programming concepts.

## Project Description

`quiz-cli` is a terminal-based quiz application built with Node.js. When you start the app, it loads quiz questions from a JSON file, lets you choose a category and the number of questions, then walks you through an interactive quiz session.

During the quiz, the app:

- tracks your score
- shows your progress
- provides explanations for answers
- reviews incorrect responses at the end
- offers the option to replay

The project is designed to be simple to extend by editing the quiz data in `data/questions.json`.

## Key Features

- Interactive command-line quiz experience
- Category selection for different question sets
- Choice of how many questions to answer
- Score tracking and final results summary
- Progress bar during the quiz
- Answer explanations after each question
- Review of incorrect answers at the end
- Replay option after completing a quiz
- Colorized terminal output for better readability
- Questions stored in JSON for easy content updates

## Technologies

- **Language:** JavaScript (ES Modules)
- **Runtime:** Node.js `>=18.0.0`
- **Built-in Node modules:**
  - `fs/promises`
  - `path`
  - `url`
  - `readline`
- **No external npm dependencies**

## Project Structure

```text
test-app/
├── data/
│   └── questions.json
├── index.js
├── package.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

### File Overview

- **`index.js`**  
  Application entry point. Loads quiz data, prompts the user, starts the quiz, and handles replay.

- **`src/quiz.js`**  
  Contains the main `Quiz` class and quiz flow logic, including question shuffling, scoring, progress rendering, and result display.

- **`src/input.js`**  
  Readline-based terminal input helpers for prompts, selections, confirmations, and pause screens.

- **`src/colors.js`**  
  ANSI color utilities used to style terminal output without external packages.

- **`data/questions.json`**  
  Quiz content organized into categories such as JavaScript Basics, Node.js Fundamentals, and General Programming.

- **`package.json`**  
  Project metadata, runtime requirements, and npm scripts.

## Prerequisites

Before running the project, make sure you have:

- **Node.js 18 or newer**
- A terminal or command-line environment

No external dependencies are required.

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/Manuelsr99/test-app.git
cd test-app
```

### 2. Install dependencies

This project does not use third-party packages, so installation is optional. If you want to initialize the project environment with npm, you can run:

```bash
npm install
```

> Note: Because the project only uses built-in Node.js modules, `npm install` will not add additional dependencies.

## How to Run the Project

You can start the quiz application using either of the following commands:

```bash
npm start
```

or

```bash
node index.js
```

## Usage

After launching the app, follow the prompts in your terminal:

1. Select a quiz category.
2. Choose how many questions you want to answer.
3. Answer each question by entering the option number.
4. Review your score and explanations at the end.
5. Choose whether to replay the quiz.

### Example Flow

```text
? Select a category: JavaScript Basics
? How many questions would you like? 5

1. What is the output of typeof [] ?
   1) object
   2) array
   3) undefined

> 1

Correct!
Explanation: Arrays are objects in JavaScript.
```

### Input Behavior

The app supports:

- **menu selection** with numeric choices
- **yes/no confirmation prompts**
- **press Enter to continue** pauses between steps

## Testing

The project includes a test script:

```bash
npm test
```

This runs:

```bash
node --test
```

At the moment, no dedicated test files are present in the repository, so the command may complete without running any tests until tests are added.

## Quiz Data

Quiz questions are stored in `data/questions.json` and grouped by category.

Current categories include:

- `javascript` — JavaScript Basics
- `nodejs` — Node.js Fundamentals
- `general` — General Programming

Each question entry includes:

- the question text
- a list of answer options
- the index of the correct answer
- an explanation

To add more questions, update the JSON file without changing the application logic.

## Implementation Notes

- The app uses **ES Modules** (`"type": "module"` in `package.json`)
- It relies on **Node.js built-in APIs only**
- Questions are loaded dynamically at runtime from JSON
- Terminal colors are implemented with custom ANSI helpers

## License

MIT.