Use Case 1: Generate Study Plan (Dashboard Main Action)
Primary Actor: Student
Goal: Create a study schedule based on inputs
Trigger: User clicks Generate Plan
Preconditions:

User has entered:

Short-term goal

Topics

Plan length (weeks)

Daily availability (time ranges)

Main Flow:

User enters goal in input box.

User enters topics as comma-separated list with optional difficulty.

User selects plan length (1–2 weeks).

User fills daily availability times (Mon–Sun).

User clicks Generate Plan.

System:

Parses topics (parseTopics())

Parses time ranges (parseRanges())

Creates study sessions (collectSlots())

Distributes topics across sessions (assignTopicsToSlots())

Renders schedule as HTML table (renderPlan())

System updates:

Summary card

Schedule table in DOM

System stores plan in local array plansStorage.

Postconditions:

A full schedule appears under scheduleArea.

Plan is stored and visible in My Plans.

Use Case 2: Clear All Inputs
Trigger: User clicks Clear
Main Flow:

User presses Clear.

System resets:

Goal

Topics

Week selection

Availability inputs

Summary text

Schedule table

Postconditions:

Dashboard becomes empty and ready for new input.

Use Case 3: Load Example Input
Trigger: User clicks Load Example
Main Flow:

System auto-fills:

Example goal

Example topics

Example 2-week plan

Example availability

User can now click Generate Plan or modify values.

Postconditions:

Example data appears in fields.

Use Case 4: Export Plan as JSON
Trigger: User clicks Export JSON
Main Flow:

System checks if any plans exist (plansStorage).

System converts plans into JSON (JSON.stringify).

Creates a blob and auto-downloads study-plans.json.

Postconditions:

User receives a JSON export of all generated plans.

Use Case 5: Print the Schedule
Trigger: User clicks Print
Main Flow:

System activates window.print().

CSS @media print hides sidebar + assistant.

Page prints clean schedule only.

Postconditions:

User gets a printed PDF / paper version.

Use Case 6: View Saved Plans (My Plans Page)
Trigger: User clicks My Plans
Main Flow:

System calls renderPlans().

For each plan in plansStorage:

A card is created.

Shows goal, topic count, weeks, sessions.

If user clicks a stored plan:

Dashboard opens.

Selected plan is re-rendered.

Postconditions:

User can view or reload any previously generated schedule.

Use Case 7: Assistant Chat – Step-by-Step Plan Creation
Primary Actor: Student
Goal: Generate a plan through chat conversation
Trigger: User types in the assistant panel
Main Flow (Matches Your assistantState Logic):

(State 0) User enters goal

(State 1) User enters topics

(State 2) User enters number of weeks

(State 3) User enters daily availability in text format

System:

Converts availability to slot objects

Assigns topics

Generates schedule

Switches user to Dashboard

Chat displays success message

System stores the plan in plansStorage

Postconditions:

Same plan appears on Dashboard as if user clicked Generate Plan manually.

Plan saved under "My Plans".

Use Case 8 (Automatic): Editable Schedule Cells
Trigger: User edits any session topic (contenteditable cells)
Main Flow:

User clicks a topic cell.

Cell becomes editable.

User types new topic text.

Postconditions:

Updated value remains on screen (not stored permanently yet).

                      +--------------------------------------+
                      |    Study Session Planner System      |
                      +--------------------+-----------------+
                                           |
                                           |
                                 (Primary Actor)
                                           |
                                       Student
                                           |
      ---------------------------------------------------------------------------------------
      |                  |                    |                       |                    |
 Generate Study Plan   Clear Inputs     View Saved Plans         Export Plan           Print Plan
      |                  |                    |                       |                    |
      ---------------------------------------------------------------------------------------
                                           |
                              Assistant Chat Interaction
                                           |
                             Create Plan Through Chat Flow
