### # Budget Expense Tracker

A lightweight front-end web application built with **HTML**, **CSS**, and **Vanilla JavaScript** to log expenses, render entries dynamically in the DOM, and calculate real-time summary stats using loops and arrays.

## Features

- **Add Expenses:** Enter a positive amount and add it to the expense list with input validation.
- **Live Summary Stats:** Computes summary metrics in JavaScript using a `for` loop over the `expenses` array:
  - **Total Spent:** Running sum of logged expenses.
  - **High Expenses (100 or more):** Tracks expenses meeting or exceeding `100`.
- **Dynamic Expense List:** Appends each new entry to the list with smooth styling and clean card layout.

## Tech Stack

- **HTML5:** Input controls, button trigger, summary stat displays, and expense list container.
- **CSS3:** Centered vertical card layout, pill badges, hover/focus states, and subtle entrance animations.
- **JavaScript (ES6+):** Event handling, array state (`expenses`), `for` loop aggregation, and DOM manipulation.

## How to Run Locally

1. Clone or download the project folder.
2. Make sure `index.html`, `style.css`, and `script.js` are in the same directory and linked properly.
3. Open `index.html` in any web browser.

## What I Practiced

- Reading and validating user input from `<input type="number">`
- Managing state in a JavaScript array and rendering `<li>` elements dynamically
- Using `for` loops and conditionals to compute summary values and update UI elements
