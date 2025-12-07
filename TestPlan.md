Study Session Planner – Test Plan

This document defines the testing strategy, test cases, and expected outcomes for the Study Session Planner Web Application.

 1. Introduction

The purpose of this Test Plan is to ensure that the Study Session Planner works correctly, is free from major bugs, and delivers a smooth user experience.
The system includes:

A dashboard

A study plan generation algorithm

Saved plans

A chat-based assistant

A premium UI

This plan covers functional, UI, usability, and performance tests.

 2. Scope of Testing
In Scope

Dashboard input fields

Topic parsing

Weekly plan creation

Time slot parsing

Schedule generation

My Plans page

Chat Assistant

Export & Print features

UI responsiveness

Error handling

Out of Scope

Backend testing (no server used)

User authentication

Mobile app version

Cloud sync

 3. Testing Levels
3.1 Unit Testing

Topic parser

Time slot parser

Slot generator

Topic assignment algorithm

Chat assistant steps

3.2 Integration Testing

Dashboard → Generate Plan → Schedule Table

Chat Assistant → Dashboard

Save Plan → My Plans → Load Plan

3.3 System Testing

Full end-to-end flow from entering goal to exporting plan

3.4 UI / UX Testing

Layout responsiveness

Button states

Scroll behavior

 4. Test Environment
Software

Google Chrome (latest)

Microsoft Edge (latest)

Firefox (optional)

Hardware

Windows 10/11

Minimum 4GB RAM

(No backend/server required)

 5. Test Cases

Below are the main test cases for the system.

 5.1 Input & Form Tests
TC-01: Enter Valid Goal
Step	Expected Result
Type any valid text in “Short-term goal”	Text appears normally
TC-02: Leave Goal Empty
Step	Expected Result
Leave goal blank and click Generate	Summary shows “Goal: ” (empty but valid)
 5.2 Topic Parsing Tests
TC-03: Valid Topics

Input:

OS:hard, DB:medium, AI:easy


Expected:

3 topics parsed

Correct difficulty applied

TC-04: Invalid Difficulty

Input:

Math:veryhard


Expected:

Difficulty becomes medium

TC-05: Empty Topics

Expected:

0 topics

Plan still generates using fallback assignments

 5.3 Availability Parsing Tests
TC-06: Valid Range

Input:

16:00-18:00


Expected:

Slot array created

Duration 2 hours

TC-07: Invalid Range

Input:

10:00-09:00


Expected:

Slot ignored

TC-08: Multiple Ranges

Input:

10:00-12:00,14:00-16:00


Expected:

2 valid sessions

 5.4 Schedule Generation Tests
TC-09: Generate Basic Plan

Steps:

Enter goal

Enter topics

Enter valid ranges

Click Generate

Expected:

Summary updates

Table appears

Sessions match available slots

TC-10: No Availability

Expected:

Table shows “No slots available”

 5.5 Chat Assistant Tests
TC-11: Chat Step Flow

Input sequence:

Goal

Topics

Weeks

Availability

Expected:

Assistant asks next step each time

At final step, plan is auto-generated

Dashboard opens automatically

TC-12: Invalid Format

Input:

Mon 16:00 to 18:00


Expected:

Assistant fails to generate slots

Shows warning

 5.6 My Plans Tests
TC-13: Save Plan

After generating:
Expected:

Plan saved in plansStorage

TC-14: Load Plan

Click saved plan
Expected:

Schedule reloads

Dashboard switches automatically

 5.7 Export & Print Tests
TC-15: JSON Export

Click Export
Expected:

study-plans.json downloads

File contains all saved plans

TC-16: Print

Click Print
Expected:

Clean printable page (no sidebar/assistant)

 5.8 UI Tests
TC-17: Sidebar Navigation

Click My Plans
Expected:

My Plans page becomes active

TC-18: Scroll Behavior

Expected:

Smooth scroll in main content

Chat scroll auto-down

 6. Exit Criteria

Testing is complete when:

All major test cases pass

No critical UI bugs

Chat assistant works end-to-end

Schedule generator produces consistent results

 7. Risks & Mitigation
 
Risk
Incorrect availability format	
Too complex topics	
Browser incompatibility	

 Mitigation
 Add validation or helper UI
 Improve parser
 Test on Chrome as primary

 8. Conclusion

This test plan ensures the Study Session Planner is stable and ready for academic use.
All key flows (input → plan generation → saving → retrieving) are thoroughly tested.