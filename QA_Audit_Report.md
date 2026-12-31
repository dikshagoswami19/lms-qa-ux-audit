# Quality Assurance and User Experience Audit Report

## 1. Executive Summary

This audit evaluates the functional reliability and usability of the DBERT LMS through manual testing and evidence-based observations.

The primary findings concern checklist accessibility, AI Tutor response relevance, reported attendance inaccuracies, and ambiguity in task instructions.

## 2. Testing Methodology

The audit was conducted using an existing enrolled learner account on Windows 11 and Google Chrome.

Testing methods included:

- Manual functional testing
- Comparative interface testing
- Exploratory testing
- Expected versus actual result analysis
- Screenshot-based documentation
- Qualitative user experience evaluation

## 3. Checklist Generator Testing

### Task #108 - Initial Test

Result: FAIL

The technical briefing instructed learners to click Generate Outline & Proof Checklist.

However, the button was not visible during the initial inspection of Task #108.

Expected Result:
The generator button and mode badge should be displayed.

Actual Result:
The required button and mode badge were not visible.

Loading Time: Not applicable.
Error Message: No explicit error displayed.

Evidence:

![Task 108](%23Task108.png)

### Task #101 - Comparative Test

Result: PASS

The checklist generation feature was available on Task #101 within the same LMS session and browser.

Displayed Mode Configuration:
BYOK Gemini + Fallback

Displayed Engine:
gemini-flash-lite-latest

Structured checklist output was successfully obtained. The output included an outline, program fact card, technical questions, source gaps, verification steps and disclosure requirements.

Exact generation latency and the actual backend used were not independently verified.

Evidence:

![Task 101](%23Task101.png)

The comparison suggests a possible task-specific interface or configuration issue. The underlying technical cause has not been confirmed.

## 4. Checklist Output Review

The generated checklist emphasizes:

- Factual problem definition.
- Reproducible testing procedures.
- Expected versus observed results.
- Evidence-supported recommendations.
- Transparent assistance and affiliation disclosures.

These principles were incorporated into the documentation of this audit.

The generated program fact card and originality requirements were not independently verified and are not presented as audit findings.

See: [Checklist Output Review](Checklist_Output.md)

## 5. AI Tutor Testing

Result: FAIL (Context Relevance)

The AI Tutor provided enrollment-related promotional messages despite the tester already being enrolled.

During previous learning interactions, the tester also observed:

- Vague technical explanations.
- Insufficient guidance regarding subtopic completion.
- Excessive positive reinforcement.
- Positive evaluation of incomplete or incorrect answers.

The attached screenshot directly supports the enrollment prompt finding. The other reported response-quality issues require further controlled testing.

Response Latency: Not formally measured.
Streaming Behaviour: Not formally evaluated.

Evidence:

![AI Tutor](AI%20Tutor.png)

## 6. Attendance Tracking

Result: Reported Discrepancy

The tester observed differences between the time spent actively studying on the LMS and the attendance recorded on the dashboard.

This creates uncertainty regarding the mandatory weekly learning requirement.

The exact before-and-after readings for a controlled four-minute attendance test were not documented.

Further testing is required to determine the magnitude, frequency and technical cause of this discrepancy.

## 7. Sprint and Bounty Task Usability

The tester experienced difficulty interpreting:

- Project objectives.
- Required deliverables.
- Execution and submission steps.
- The distinction between example content and original work.
- External platform publication requirements.

Clearer task descriptions and structured completion checklists would reduce confusion.

## 8. External Posting Experience

A previous Reddit post associated with a bounty activity was removed by Reddit's filters.

The post contained fellowship-related information and enrollment links.

The promotional nature of the content may have contributed to the removal, but the precise moderation reason is unconfirmed.

Evidence:

![Reddit Removal](Reddit.png)

This is an external platform outcome and is not classified as a confirmed LMS software defect.

## 9. Conclusion

The audit identified opportunities to improve interface consistency, AI Tutor relevance, attendance transparency and task instruction clarity.

Further controlled testing is recommended for AI response accuracy, streaming latency and attendance synchronization.

All findings distinguish directly observed evidence from reported experiences requiring further verification.
