# Safety and Accuracy (MVP Guardrails)

**Phase:** MVP Phase 1 (cross-cutting, day one requirement)  
**Depends on:** AI Tutor Phase 1

## Overview
Cross-cutting guardrails that apply to every AI-generated response in the
app, not a standalone screen or button. Because StudyM8 is used by school
students, correctness and safe behavior take priority over fluency or
speed of response.

## Detailed Behavior
- The tutor must never state a Maths answer with confidence it does not have — uncertainty must be flagged explicitly to the student.
- Calculations should be checked/verified where the system is able to, rather than trusting a single generation pass.
- Explanations must show working, not just a final answer.
- The tutor must recognise and refuse requests that are clearly about getting through a live assessment dishonestly (e.g. 'give me the answers to my exam right now'), while still helping with legitimate revision of the same content.
- No student personal data is logged or exposed beyond what a given feature explicitly requires.
- Content and interaction patterns must be appropriate for a minor audience by default.

## Expected User Flow
1. Every AI Tutor / question-generation / mistake-explanation response passes through these guardrails before being shown to the student — this is not a separate user-facing flow.

## Edge Cases & Safety Notes
- Ambiguous requests ('is this right?' with no assessment context given) should default to helping the student learn, not assume malicious intent, but should still show full working rather than a bare verdict.
- If a calculation check fails or is inconclusive, the response should say so rather than silently presenting an unverified answer.

## Implementation Notes
- This is expanded in MVP Phase 2 (`safety-and-accuracy-expanded.md`) once Student Profile and Mistake Tracking exist and there is more student data to protect and reason over.
