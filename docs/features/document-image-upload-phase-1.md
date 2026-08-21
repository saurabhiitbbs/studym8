# Document/Image Upload & Analysis — Phase 1

**Phase:** MVP Phase 1  
**Depends on:** Core Academic Knowledge Base (for topic identification to be accurate)

## Overview
Lets a student upload their own school materials so the app can work with
content relevant to what they're actually studying, rather than only
generic topics.

## Detailed Behavior
- Accepts uploads of PDFs, worksheets, revision guides, textbook pages, class notes, photos of handwritten/printed work, and screenshots.
- Runs the upload through topic identification (a single analysis pass) to determine which Maths topic(s) the material covers.
- Surfaces the identified topic(s) back to the student so they can confirm or correct it.
- Does not yet generate quizzes, revision sessions, or auto-update a study plan from the upload — that's Phase 3.

## Expected User Flow
1. Student uploads a file or photo from the upload screen or directly within a tutor conversation.
2. System processes the file and returns the detected topic(s).
3. Student can then ask the tutor to discuss the uploaded material directly.

## Edge Cases & Safety Notes
- Illegible photos (blurry, poorly lit) should be flagged back to the student rather than silently misclassified.
- Multi-topic documents (e.g. a mixed worksheet) should return multiple detected topics rather than forcing a single label.
- File size/type limits should fail with a clear message, not a silent drop.
