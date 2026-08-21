# Practice Question Generator

**Phase:** MVP Phase 5  
**Depends on:** Maths Topic System

## Overview
An on-demand engine for generating fresh Maths practice questions. This is
the first genuinely open-ended "give me questions" feature in the MVP, and
the foundation quizzes/mocks build on later.

## Detailed Behavior
- Accepts natural-language requests like 'give me 10 questions on simultaneous equations' or 'harder percentage questions'.
- Generates genuinely new questions rather than pulling from a fixed repeated pool.
- Supports rough difficulty adjustment via direct request (e.g. 'easier', 'harder') in MVP — automatic difficulty adaptation based on tracked performance is post-MVP (requires Student Profile).
- Questions are grounded in the Maths Topic System / Knowledge Base, not freeform.

## Expected User Flow
1. Student requests practice questions by topic (and optionally difficulty) via text.
2. System generates and returns the requested number of questions.
3. Student can request more, or ask for a specific question to be explained (hands off to AI Tutor).

## Edge Cases & Safety Notes
- Requests for an unsupported topic should say so rather than generating off-syllabus content.
- Very large requests (e.g. '500 questions') should be capped with a clear message rather than silently truncated or timing out.
