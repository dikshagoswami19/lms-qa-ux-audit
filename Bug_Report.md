# Bug and Issue Tracking Report

## Issue Classification

| ID | Issue | Severity | Suggested Priority | Evidence Status |
|---|---|---|---|---|
| BUG-001 | Missing checklist on Task #108 | High | P1 | Screenshot |
| BUG-002 | Enrollment prompts in AI Tutor | Medium | P2 | Screenshot |
| BUG-003 | Inaccurate AI answer evaluation | Medium | P2 | Reported |
| BUG-004 | Attendance tracking discrepancy | Potentially High | P1 | Retest Required |
| UX-001 | Unclear task instructions | Medium | P2 | Reported |
| UX-002 | External posting guidance | Medium | P2 | Removal Screenshot |

## BUG-001: Missing Checklist Generator

Component: Bounty Task Guide

Description:
The checklist generation feature is missing from Task #108 but available on Task #101.

Expected:
The required checklist generator should be available on Task #108.

Actual:
The button and mode badge are absent.

Impact:
The tester cannot complete the first prescribed audit step.

Suggested Fix:
Review task-specific visibility rules and configuration.

Evidence:
[Task 108](screenshots/01_task108_missing_checklist.webp)
[Task 101](screenshots/02_task101_checklist_available.webp)

## BUG-002: Inappropriate AI Enrollment Prompt

Component: AI Tutor

Description:
The AI Tutor provides enrollment-related promotional instructions to an existing fellow.

Impact:
Distracts from technical learning and creates confusion.

Suggested Fix:
Improve enrollment-context awareness and remove unnecessary promotional prompts.

Evidence:
[AI Tutor Response](screenshots/03_ai_tutor_promotional_response.webp)

## BUG-003: Inaccurate Answer Evaluation

Component: AI Tutor Assessment

Description:
The tester reported that incorrect or incomplete answers were sometimes positively validated.

Impact:
May reduce assessment reliability and learner understanding.

Suggested Fix:
Introduce rubric-based answer evaluation and corrective feedback.

Verification Status:
Additional controlled test evidence required.

## BUG-004: Attendance Tracking Discrepancy

Component: Attendance Monitoring

Description:
Reported inconsistencies between active study time and dashboard attendance.

Impact:
May affect the learner's ability to monitor weekly requirements.

Suggested Fix:
Review attendance heartbeat and synchronization behaviour.

Verification Status:
Controlled before-and-after attendance test required.

## UX-001: Unclear Task Execution Instructions

Description:
The tester reported difficulty identifying task requirements, expected deliverables, and submission steps.

Suggested Fix:
Provide structured instructions and deliverable checklists.

## UX-002: External Posting Guidance

Description:
A previous Reddit submission was removed by Reddit's filters.

Suggested Fix:
Provide platform-specific guidance and distinguish original writing from reference content.

Evidence:
[Reddit Removal](screenshots/04_reddit_post_removed.webp)

Note:
Severity and priority classifications are proposed by the tester. They have not been confirmed by the development team.
