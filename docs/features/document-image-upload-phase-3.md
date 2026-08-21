# Document/Image Upload & Analysis — Phase 3

**Phase:** MVP Phase 2, Release Phase 2  
**Depends on:** Document/Image Upload & Analysis Phase 2, Practice Question Generator, Personalised Study Plans

## Overview
Fully automates the upload pipeline: uploads now directly produce revision
sessions/quizzes and automatically update the student's study plan without
manual steps.

## Detailed Behavior
- Automatically creates a revision session or quiz from an uploaded document's detected topics, without the student manually requesting it.
- Automatically adds newly detected topics to the student's active study plan.

## Expected User Flow
1. Student uploads a worksheet.
2. System detects topics (Phase 1 behavior) and generates a quiz from them without being asked.
3. Detected topics not already in the study plan are added automatically, with the student notified of the change.

## Edge Cases & Safety Notes
- Auto-adding to a study plan should not silently override a plan the student has manually customised — flag the suggested addition for confirmation if the plan has manual edits.
