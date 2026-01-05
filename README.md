# CS50 Problem Set 8 - Trivia

This repository contains my solution for the "Trivia" problem from Harvard's CS50 course. The project involves creating an interactive webpage using HTML, CSS, and JavaScript that presents users with trivia questions and provides instant feedback.

## Files

`index.html` : The main structure of the webpage, containing the HTML markup and embedded JavaScript logic for validating answers.

`styles.css` : The stylesheet (referenced in the HTML) that defines the visual layout, colors, and fonts for the page.

## Description

The webpage is divided into two sections, demonstrating different methods of user interaction and DOM manipulation:

- Part 1: Multiple Choice:

  - Presents a question about the solar system.
  - Users click buttons to select an answer.
  - JavaScript highlights the selected button visually.
  - Upon clicking "Check Answer", the selection is validated.

- Part 2: Free Response:

  -Presents a question about Earth's geography.
  -Users type their answer into a text input field.
  -Upon clicking "Check Answer", the text is read and validated against acceptable answers.

## Output Behavior

The page utilizes event listeners to provide immediate visual feedback:

- Selection State: In Part 1, clicking an option turns the button blue to indicate it is the currently selected answer.

- Correct Answer:

  - Multiple Choice: If the correct button ("Mars") is confirmed, it turns green and "Correct!" text appears.
  - Free Response: If the input matches "7" or "seven", the input box turns green and "Correct!" text appears.

- Incorrect Answer:

  - Multiple Choice: If a wrong button is confirmed, it turns red and "Incorrect" text appears.
  - Free Response: If the input does not match, the input box turns red and "Incorrect" text appears.

## Example Interaction

Part 1:

User clicks "Venus" -> Button turns Blue.

User clicks "Check Answer" -> Button turns Red, text says "Incorrect".

User clicks "Mars" -> Button turns Blue.

User clicks "Check Answer" -> Button turns Green, text says "Correct!".

Part 2:

User types "Seven" -> Clicks "Check Answer" -> Input turns Green.

## How to Run

Ensure both `index.html` and `styles.css` are in the same directory.

Open `index.html` in any modern web browser.
