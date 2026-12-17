# Quiz App

A timed HTML quiz that loads its questions from a JSON file.

**[Live demo](https://quizappmtma.netlify.app)**

![A question](screenshots/preview-1.jpg)

## Features

- Six multiple-choice questions
- Short countdown for each question, with automatic submit
- Progress dots and a final score

## How to use

1. Choose an answer and click **submit answer** before the time runs out
2. Your score appears after the last question
3. To use your own questions, edit `html-question.json` and keep the same format

## Run it locally

```bash
git clone https://github.com/Mtma2004/quiz-app.git
cd quiz-app
npx serve .
```

Then open the address printed in the terminal. A local server is needed here (opening `index.html` directly will not work), because the questions are fetched from a JSON file.

## Built with

HTML, CSS, JavaScript

## Screenshots

**Final result**

![Final result](screenshots/preview-2.jpg)
