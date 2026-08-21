# AI Tutor — Phase 3

**Phase:** MVP Phase 2, Release Phase 1  
**Depends on:** Practice Question Generator, Student Full Profile Tracking

## Overview
Gives the tutor memory: it can now generate extra practice tied to real
performance data and remember a student's weak areas across sessions,
rather than treating every conversation as a blank slate.

## Detailed Behavior
- Generates extra practice questions targeted at the student's actual tracked weak areas, not just whatever topic they last asked about.
- Adjusts question/explanation difficulty automatically based on tracked performance, not just self-reported ability.
- Remembers progress and weak areas across sessions — a returning student should not have to re-explain what they struggle with.

## Expected User Flow
1. Student returns after a previous session.
2. Tutor references their tracked weak topics without being reminded.
3. Tutor proactively suggests practice on a known weak area alongside whatever the student asked about.

## Edge Cases & Safety Notes
- If Student Profile data is sparse (new-ish student), the tutor should fall back to Phase 2 behavior gracefully rather than making confident claims about weaknesses from thin data.
