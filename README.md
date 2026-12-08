# Grade Checker – Give Your Code a Face

## 1. Student Information

- **Name:** Elissa Shyaka
- **Course:** CS111-Intro to Computing
-**Cohort:** D
- **Project Name:** Grade Checker
- **App Name:** GradeWise

## 2. Project Description

GradeWise is a student grade-checking application that allows users to enter their names and scores for three courses: Intro to Computing, Calculus, and FDE. The application calculates each course grade, the total score, and the average score. It also displays an overall verdict of Pass or Fail.

## 3. Live Application

**Try the application here:**  
https://gradewise-course-compass.lovable.app

## 4. How to Run the Python Program

1. Download or clone this GitHub repository.
2. Open the project folder in a Python environment, such as VS Code or Google Colab.
3. Open the `main.py` file.
4. Run the program.
5. Follow the instructions displayed in the terminal to enter the student's name and course scores.

## 5. Testing and Comparison

The following tests should be performed using both the Python program and the GradeWise application.

| Test | Inputs | Expected Python Output | App Output |
|---|---|---|---|
| 1. Normal scores | Name: Elissa; Intro: 85; Calculus: 75; FDE: 65 | Grades: A, B, C; Total: 225; Average: 75; Pass | Enter result after testing |
| 2. Grade boundaries | Intro: 80; Calculus: 70; FDE: 60 | Grades: A, B, C; Total: 210; Average: 70; Pass | Enter result after testing |
| 3. Overall Fail | Intro: 40; Calculus: 40; FDE: 40 | Grades: F, F, F; Total: 120; Average: 40; Fail | Enter result after testing |
| 4. Invalid low score | Intro: -5, then 80; Calculus: 70; FDE: 60 | Rejects -5; Grades: A, B, C; Total: 210; Average: 70; Pass | Enter result after testing |
| 5. Invalid high score | Intro: 101, then 100; Calculus: 99; FDE: 98 | Rejects 101; Grades: A, A, A; Total: 297; Average: 99; Pass | Enter result after testing |

**Note:** For tests 4 and 5, enter `Y` again after the invalid score so you can enter the valid score. Then enter `N` when you finish each course.

## 6. Reflection

The Python program's input, calculations, loops, and conditional statements are still recognisable in the application. However, the terminal-based interface changed into a visual web interface with input fields and buttons. I compared the results using different test cases to check whether the application followed the original grading rules. AI helped improve the application's design and usability. Before sharing it with students, I would test it further, improve error messages, and make sure the results are accurate and easy to understand.

## 7. Project Files

- `main.py` – Original Python Grade Checker program.
- `plan.png` – Flowchart showing the program's logic.
- `AI_USE.md` – AI platform and prompts used during development.
- `screenshots/` – Screenshots of the completed application.
- `README.md` – Project description, instructions, test results, and reflection.