# Student Full Profile Tracking

**Phase:** MVP Phase 2, Release Phase 3  
**Depends on:** Student Onboarding

## Overview
The central data layer that most post-MVP personalisation features depend
on. This is infrastructure-heavy: it needs to aggregate and interpret
activity, not just store raw logs.

## Detailed Behavior
- Tracks class, school, and year group (extends onboarding data).
- Tracks topics studied, questions attempted, and accuracy per topic.
- Tracks time spent studying.
- Tracks quiz and test performance over time.
- Tracks common mistake patterns (feeds from Mistake Tracking).
- Derives weak/strong topic scoring and performance trend detection from the above — this is more than a raw log; it should answer 'is this student getting better or worse at X' on request.

## Expected User Flow
1. Built up passively as the student uses AI Tutor, Practice Questions, and (later) Quizzes/Mocks — no direct student-facing input screen beyond what Onboarding already captures.

## Edge Cases & Safety Notes
- Data must be handled per applicable privacy/data-protection requirements for minors — do not expose raw profile data beyond what a consuming feature needs.
- Trend detection needs a minimum data threshold before making claims — avoid false-confidence conclusions ('weak at X') from one or two data points.
