# AI Tutor — Phase 2

**Phase:** MVP Phase 3  
**Depends on:** AI Tutor Phase 1, Maths Topic System

## Overview
Upgrades the tutor's pedagogy from Phase 1's straightforward explain/answer
loop into genuinely adaptive, Socratic teaching.

## Detailed Behavior
- Can present multiple valid solving methods for the same problem when relevant, not just one fixed method.
- Defaults to asking the student guiding questions rather than immediately supplying the answer, escalating to more direct help only as needed.
- Provides hints on explicit request, calibrated to be a nudge rather than a giveaway.
- Adapts explanation depth and vocabulary based on the student's stated age/ability from Onboarding.

## Expected User Flow
1. Student is stuck on a problem and asks for help.
2. Tutor asks a guiding question instead of the answer.
3. If the student is still stuck, they can explicitly request a hint.
4. Tutor gives a calibrated hint, not the full solution.
5. If the student solves it, tutor can show an alternative method as a bonus.

## Edge Cases & Safety Notes
- A student repeatedly asking for hints without attempting should still eventually get to a full worked explanation — the Socratic loop should not indefinitely stonewall a genuinely stuck student.
- Adapting to 'ability' must be based on explicit onboarding input in MVP (no performance-based adaptation yet — that requires Student Profile, which isn't in MVP).
