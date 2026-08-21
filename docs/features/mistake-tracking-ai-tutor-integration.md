# Mistake Tracking + AI Tutor Integration

**Phase:** MVP Phase 2, Release Phase 5  
**Depends on:** Mistake Tracking (Report Only), AI Tutor Phase 3

## Overview
The heavier upgrade to the Mistake Bank: the tutor can now actively
reference and generate targeted practice from a student's mistake history,
using retrieval rather than just a filterable list.

## Detailed Behavior
- Tutor can reference specific past mistakes in conversation (e.g. 'you made a sign error on a similar question last week').
- Generates targeted practice questions specifically matched to a student's past mistake patterns, using similarity retrieval over the mistake history (vector DB / embeddings).
- Tracks whether a previously-logged mistake type appears resolved (student now consistently gets similar questions right) or still active.

## Expected User Flow
1. Student asks for practice or opens the Mistake Bank.
2. System retrieves similar past mistakes and generates practice specifically targeting that pattern.
3. As the student improves, the related mistake entries are marked resolved rather than surfaced again indefinitely.

## Edge Cases & Safety Notes
- Resolved-vs-active status should require sustained correct performance, not a single lucky correct answer, before marking a mistake pattern resolved.

## Implementation Notes
- This is the RAG-heavy build flagged early in planning: vector DB + embeddings + retrieval logic. Isolate this from the Phase 4 cheap version so the simple version keeps working even if this build slips.
