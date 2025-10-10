🧩 Project Title

Interactive Quiz Application (with Login and Leaderboard)

📝 Description

This project is a web-based interactive quiz platform that allows users to log in, select a programming language, and attempt timed multiple-choice quizzes.
It provides a smooth, responsive user experience with real-time timer, result evaluation, and a leaderboard that stores top scores using localStorage.

The application is built entirely using HTML, CSS, and JavaScript, with no backend — making it ideal for frontend development projects or educational demos.

🌟 Uniqueness

Unlike basic quiz apps, this one integrates a login system, language selection, timer, and persistent leaderboard.

Uses only client-side technologies (HTML, CSS, JS) — no frameworks or servers.

Implements localStorage to remember user data and high scores even after page reload.

Stylish modern UI with background image, glowing highlights, gradient buttons, and animations.

Supports multiple quiz categories (Python, Java, C, C++) in one interface.

Built with responsive layout, works well on both mobile and desktop browsers.

⚙️ Features
1. Login System

Validates email format and password length.

Demo account: admin@admin.com / 1234

Remembers user’s email using browser localStorage.

2. Language Selection

Offers four programming languages:

Python

Java

C

C++

Personalized welcome message displayed after login.

3. Timed Quiz

Each question has 15 seconds countdown.

Automatic disable of options after timer runs out.

Correct and incorrect answers highlighted with colors.

4. Dynamic Question Loading

Questions and options load dynamically from JavaScript object arrays.

Smooth “Next Question” transition without reloading the page.

5. Score and Result Page

Displays total score with user’s email and language category.

Shows performance summary after quiz completion.

6. Leaderboard (Persistent)

Top 5 high scores saved and displayed using localStorage.

Shows user email, selected language, and score ratio.

Scrollable and visually styled leaderboard list.

7. Responsive Design

Automatically adjusts layout for smaller screens.

Center-aligned, modern dark-glass style container.

Gradient buttons and text glow effects for better UX.

💻 Output Content / Expected Output

When you run the code in a browser, the following pages appear sequentially:

🟢 1. Login Page

Title: “Login to Start the Quiz”

Two input boxes (Email, Password)

Login button

Displays test account info (admin@admin.com
 / 1234)

Error messages shown for invalid input.

Example Output:

Welcome screen with glowing title, glass effect box, background image, and “Login” button.

🟣 2. Language Selection Page

After successful login:

“Welcome, user@example.com
! Please select a language to start the quiz.”

Four buttons: Python, Java, C, C++

When clicked → starts the corresponding quiz.

🟡 3. Quiz Page

Shows question number and question text.

Four clickable option buttons.

Timer: “Time Left: 15s” (updates every second)

Next Question button (appears after answer selection or time expiry).

Example:

Question: “Who developed Python?”
Options: Guido van Rossum, Dennis Ritchie, James Gosling, Bjarne Stroustrup
If selected wrong → red highlight, correct answer turns green.

🔵 4. Result Page

After last question:

Shows your final score:

“Result for user@example.com
: You scored 8 out of 10!”

Displays Top 5 leaderboard with email, language, and score.

“Restart Quiz” button to refresh and play again.
