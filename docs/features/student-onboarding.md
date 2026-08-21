# Student Onboarding

**Phase:** MVP Phase 1  
**Depends on:** Login/Signup

## Overview
The first-run flow that captures the minimum information needed for the
tutor to be appropriately calibrated from the very first conversation.

## Detailed Behavior
- Captures year group and curriculum.
- Captures a basic self-reported ability/confidence signal (a single question in MVP — not a full diagnostic assessment).
- This data feeds directly into AI Tutor Phase 2's ability-adaptation behavior.

## Expected User Flow
1. Student signs up.
2. Student selects year group and curriculum.
3. Student answers one basic confidence/ability question.
4. Student lands on the dashboard / tutor.

## Edge Cases & Safety Notes
- Onboarding must be skippable-but-defaulted (e.g. a sensible default year group) rather than blocking access if a student abandons it partway — but the tutor experience will be less calibrated until it's completed.
