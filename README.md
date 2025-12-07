Study Session Planner Web App

The Study Session Planner is a smart web that converts a student’s academic goal into a structured 1–2 week study plan.
It allows you to enter topics, set availability for each day, and generate a personalized schedule.
You can also save, view, export, print, and regenerate plans.

This app also includes a built-in AI-style Assistant Chat that guides you step-by-step to create a plan.

Features:

✔ Dashboard

Goal input

Topic list input (comma separated)

Multi-week support

Daily availability inputs (time ranges: hh:mm–hh:mm)

Generate plan

Clear inputs

Load Example

Summary view

Editable schedule

✔ Study Plan Engine (based on code)

Parses topics

Parses daily availability

Builds time slots

Distributes topics into slots

Renders a full study schedule

Saves plans in memory

✔ My Plans Page

Shows all saved plans

Open any old plan on dashboard

Persistent during session

✔ Assistant Chat

Step-by-step guided input

Handles:

Goal

Topics

Weeks

Availability

Auto-generates plan and takes you to dashboard

✔ Export & Print

Export plans to JSON file

Clean print mode without sidebar

📁 Project Structure
/STUDYPLANEER
│
├── index.html
├── README.md
├── ProblemStatement.md
├── UseCases.md 
├── UI-Sketch-and-Vision.md
├── ReleaseRoadmap.md
├── AI-log.md
└── TestPlan.md

🛠 How to Run 
Method 1 — Open Directly

Download project folder

Open index.html in any browser

App runs automatically

Method 2 — Using VS Code

Open folder in VS Code

Install Live Server extension

Right-click index.html → Open with Live Server

App launches at http://127.0.0.1:5500/index.html

🌐 Technologies Used
Purpose	Technology
Structure	HTML
Styling	CSS
Logic	JavaScript
Storage	Browser Memory (Runtime)
Export	JSON Blob
📚 How the Planner Works (System Logic)
1. Parse Inputs

Goal

Topics

Week count

Daily time ranges

2. Create All Possible Daily Slots

function:
collectSlots(startDate, numDays, ranges)

3. Distribute Topics Across Slots

function:
assignTopicsToSlots(slots, topics)

4. Render Output

renderPlan(plan)
Creates a schedule table grouped by date.

5. Save in Memory

Plan object stored in plansStorage[].

🎨 UI Overview

Modern sidebar navigation

Dashboard → Main planner

My Plans → Saved plans shown as cards

Assistant → Chat-based plan generator

Responsive layout

Clean print layout

🧪 Project Includes

The repository contains the required documentation:


 README.md
 ProblemStatement.md
 UseCases.md 
 UI-Sketch-and-Vision.md
 ReleaseRoadmap.md
 AI-log.md
 TestPlan.md

📖 Academic Integrity Note

This project was developed with guidance from AI (ChatGPT), but all implementation work, code integration, testing, and understanding belong to me.
I can explain the source code, logic, and design decisions.

👩‍💻 Author

Tayyaba Ali
BSCS Student