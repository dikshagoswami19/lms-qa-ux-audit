# LMS Quality Assurance & UX Audit

## Project Overview

This project presents a manual Quality Assurance (QA) and User Experience (UX) audit of the DBERT Learning Management System (LMS), conducted in connection with Bounty #108.

The audit focuses on checklist generation, AI Tutor response quality, attendance tracking, task instruction clarity, and external submission usability.

## Testing Environment

| Parameter | Details |
|---|---|
| Tester | Diksha Goswami |
| Role | Data Analyst Fellow |
| Initial Audit Date | 28 December 2026 |
| Operating System | Windows 11 |
| Browser | Google Chrome |
| Testing Method | Manual Functional and Exploratory Testing |

## Project Objectives

- Identify functional and interface inconsistencies.
- Evaluate AI Tutor response quality and context awareness.
- Investigate attendance tracking discrepancies.
- Assess the clarity of sprint and bounty instructions.
- Document findings using screenshots and reproducible testing steps.
- Recommend actionable improvements.

## Testing Summary

| Test ID | Component | Result |
|---|---|---|
| TC-01 | Task #108 Checklist Availability | FAIL - Initial Test |
| TC-02 | Task #101 Checklist Generation | PASS |
| TC-03 | AI Tutor Context Awareness | FAIL |
| TC-04 | AI Tutor Answer Evaluation | Further Verification Required |
| TC-05 | Attendance Tracking | Discrepancy Reported |
| TC-06 | Task Instruction Clarity | Needs Improvement |
| TC-07 | Reddit Submission | Removed by External Platform |
| TC-08 | Checklist Output Review | Reviewed |

## Evidence Highlights

### Evidence 1: Missing Checklist Button on Task #108

The required checklist generation button was not visible during the initial test.

![Task 108](%23Task108.png)

### Evidence 2: Available Checklist Button on Task #101

The checklist generator was available on another task within the same LMS session.

![Task 101](%23Task101.png)

### Evidence 3: AI Tutor Promotional Response

The AI Tutor provided enrollment-related promotional instructions despite the tester already being enrolled.

![AI Tutor](AI%20Tutor.png)

### Evidence 4: Reddit Post Removal

A previous bounty-related post was removed by Reddit's filters. The precise moderation reason was not independently verified.

![Reddit Removal](Reddit.png)

## Project Documentation

- [Detailed QA Audit Report](QA_Audit_Report.md)
- [Manual Test Cases](Test_Cases.md)
- [Bug and Issue Report](Bug_Report.md)
- [Improvement Recommendations](Recommendations.md)
- [Checklist Output Review](Checklist_Output.md)

## Skills Demonstrated

- Manual Software Testing
- Functional Testing
- Exploratory Testing
- Comparative Testing
- Defect Documentation
- AI Response Evaluation
- Business Analysis
- UX Analysis
- Evidence-Based Technical Reporting

## Limitations

The audit is based on a single learner's experience and documented LMS interactions. Exact AI response latency, attendance counter readings, and certain response accuracy observations require further controlled testing.

## Affiliation and Assistance Disclosure

I am a DBERT fellow conducting this audit as part of my learning and project activities.

AI assistance was used to structure and edit the documentation. The observations and screenshots are based on my own interactions with the LMS.

This project represents manual QA testing and does not claim to include automated testing or software development.
