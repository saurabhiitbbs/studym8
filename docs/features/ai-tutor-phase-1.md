# AI Tutor — Phase 1

**Phase:** MVP Phase 1  
**Depends on:** Maths Topic System (starter set), Safety and Accuracy guardrails

## Overview
The core conversational tutor. This is the first thing a student interacts
with and the foundation every later AI Tutor phase builds on. It should
feel like a personal tutor explaining things one-on-one, not a generic
chatbot.

## Detailed Behavior
- Explains Maths topics in simple, age-appropriate language.
- Breaks explanations into clear, ordered steps rather than a single wall of text.
- Provides at least one worked example per explanation.
- Answers direct student questions about the topic being discussed.
- When a student submits an answer or working, identifies whether it is correct.
- If incorrect, explains specifically *why* it is wrong (not just 'that's wrong, try again').
- Actively encourages active recall: prompts the student to attempt a question or recall a fact before revealing an explanation, rather than leading with the answer.
- Responses stay scoped to the starter Maths topic set defined for MVP Phase 1 (full topic coverage comes in Phase 2 of the Maths Topic System).

## Expected User Flow
1. Student opens the tutor and either picks a topic or types a question.
2. Tutor responds with a step-by-step explanation and a worked example.
3. Tutor prompts the student to try a related question themselves.
4. Student submits an answer.
5. Tutor confirms correct, or explains the specific error if incorrect.

## Edge Cases & Safety Notes
- If a student asks about a topic outside the MVP starter set, the tutor should say so clearly rather than improvising ungrounded content.
- If the tutor is not confident in an answer, it must say so rather than presenting a guess with false confidence (see Safety and Accuracy).
- Must not simply hand over a full worked solution when the student has not attempted the question themselves, except when the student explicitly asks for the answer after making an attempt.
