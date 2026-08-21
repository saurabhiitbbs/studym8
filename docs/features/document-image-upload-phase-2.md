# Document/Image Upload & Analysis — Phase 2

**Phase:** MVP Phase 4  
**Depends on:** Document/Image Upload & Analysis Phase 1, AI Tutor Phase 2

## Overview
Makes uploaded material directly actionable: the tutor can now explain a
specific question from an upload and generate similar practice questions
from it.

## Detailed Behavior
- Student can point to a specific question within an uploaded document and ask the tutor to explain it.
- Tutor's explanation follows the same step-by-step, Socratic approach as AI Tutor Phase 2.
- On request, generates 1-2 new questions similar in style/topic/difficulty to the uploaded one.

## Expected User Flow
1. Student uploads a worksheet (Phase 1 behavior) and gets topics identified.
2. Student selects/points to a specific difficult question on the worksheet.
3. Tutor explains that question.
4. Student asks for similar practice — tutor generates 1-2 new questions in the same style.

## Edge Cases & Safety Notes
- If the pointed-to question is illegible or ambiguous, ask the student to clarify or re-upload rather than guessing at the question content.
- Generated similar questions must not be near-duplicates that trivially match answers already visible in the original document.
