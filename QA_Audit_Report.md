# Quality Assurance & UX Audit Report

## 1. Executive Summary

A manual QA audit of the DBERT LMS was conducted to identify functional defects, evaluate AI Tutor behaviour, assess attendance tracking reliability, and identify user experience issues.

The audit identified a task-specific checklist availability issue, inappropriate enrollment prompts within the AI Tutor, reported attendance discrepancies, and unclear task execution guidelines.

## 2. Testing Environment

| Parameter | Details |
|---|---|
| Tester | Diksha Goswami |
| Date | 28 December 2026 |
| Operating System | Windows 11 |
| Browser | Google Chrome |
| Platform | DBERT LMS |
| Testing Type | Manual and Exploratory |
| Bounty ID | 108 |

## 3. Checklist Generator Evaluation

### Task #108

Result: FAIL

The Generate Outline & Proof Checklist button mentioned in the technical briefing was not available on the task guide page.

No mode badge or explicit error message was displayed. Loading time could not be measured because the generation feature could not be initiated.

Evidence:

![Task 108](screenshots/01_task108_missing_checklist.webp)

### Comparative Test – Task #101

Result: PASS (Checklist Generation)

The checklist generation button was available on Task #101 within the same browser and LMS session.

Displayed mode configuration:
BYOK Gemini + Fallback

Displayed engine:
gemini-flash-lite-latest

The generated checklist contained an outline, program fact card, technical questions, source gaps, verification steps, and disclosure requirements.

Exact loading time and the actual generation backend were not independently verified.

Evidence:

![Task 101](screenshots/02_task101_checklist_available.webp)

## 4. AI Tutor Evaluation

The AI Tutor repeatedly provided enrollment-related promotional messages despite the tester already participating in the fellowship.

Additional issues reported during learning interactions included:

- Insufficient technical depth.
- Vague explanations.
- Unclear subtopic completion requirements.
- Excessive positive reinforcement.
- Approval of incorrect or incomplete answers.

The attached evidence directly demonstrates an enrollment prompt. Other response quality observations require additional conversation examples for independent verification.

Response latency and streaming behaviour were not formally measured.

Evidence:

![AI Tutor](screenshots/03_ai_tutor_promotional_response.webp)

## 5. Attendance Tracking

The tester reported inconsistencies between active learning duration and recorded LMS attendance.

This creates uncertainty regarding completion of the mandatory weekly learning requirements.

The exact four-minute controlled test readings were not recorded. Therefore, the attendance issue remains a reported discrepancy requiring further reproduction and verification.

## 6. Sprint and Bounty Task Usability

Several sprint and bounty instructions were difficult to interpret.

The tester experienced uncertainty regarding:

- Required deliverables.
- Task execution steps.
- Original content versus AI-generated reference material.
- External platform submission guidelines.
- Final submission requirements.

## 7. Reddit Submission Issue

A Reddit post prepared during a previous bounty activity was removed by Reddit's filters.

The post included program-related links and enrollment information.

The promotional nature of the content may have contributed to the removal, but the exact cause was not verified.

Evidence:

![Reddit Removal](screenshots/04_reddit_post_removed.webp)

## 8. Audit Conclusion

The audit identified opportunities to improve checklist accessibility, AI Tutor relevance, attendance transparency, and task instruction clarity.

The findings should be used as constructive feedback to improve platform functionality and learner experience.

Further controlled testing is recommended for attendance accuracy, AI response evaluation, and response latency.
