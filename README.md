# AIWS - Exercise 5

## 1. Quiz App with Timer (`quiz-app.html`)

A JavaScript Quiz Application that displays 5 MCQs with a 10-second countdown timer.

### Features
- **5 Multiple Choice Questions** on JavaScript fundamentals
- **10-second countdown** using `setInterval()` / `clearInterval()`
- **Warning message** ("Only 5 seconds remaining!") when timer ≤ 5 seconds
- **Auto-submit** when timer reaches zero
- After submission all options are **disabled** and the **final score** is displayed
- Correct answers highlighted in green; incorrect selections in red

### Concepts Used
- `setInterval()` and `clearInterval()` for the countdown timer
- DOM manipulation — `getElementById()`, `querySelector()`, `querySelectorAll()`
- Disabling inputs via the `disabled` property

---

## 2. Event Countdown Timer (`event-countdown.html`)

An Event Countdown Timer embedded in an event registration form that counts down to a future date.

### Features
- Displays remaining **days, hours, minutes, and seconds** updated every second
- Shows **"Registration Closed"** when the countdown reaches zero
- All form fields are **disabled** after the deadline passes
- Includes a sample registration form (name, email, ticket type)

### Concepts Used
- `Date` object for current time and target event date
- Millisecond difference converted to days/hours/minutes/seconds using `Math.floor()` and modular arithmetic
- `setInterval()` to update the display every second; `clearInterval()` when the event time is reached
- Dynamic DOM updates for the countdown display

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/harish-MHG/AIWS-ex5.git
   ```
2. Open `quiz-app.html` or `event-countdown.html` in any modern web browser.
