# Core Academic Knowledge Base

**Phase:** MVP Phase 1 (infra, built alongside Onboarding/AI Tutor Phase 1)  
**Depends on:** None (can be built standalone)

## Overview
The curriculum-grounded content source everything else depends on for
accuracy. Without this, the AI Tutor and Practice Question Generator would
be producing generically-correct-but-not-necessarily-appropriate Maths
content instead of content matched to what UK students are actually
expected to know.

## Detailed Behavior
- Contains structured curriculum content for the MVP starter topic set: explanations, terminology, and question styles appropriate to UK school Maths.
- Aligned to the relevant UK curriculum, with GCSE alignment as the eventual target.
- Used as grounding context for AI Tutor responses and question generation — not a user-facing feature in itself.
- Structured so it can be widened later (Maths Topic System Phase 2) without a redesign.

## Expected User Flow
1. Not directly user-facing. Every AI Tutor / question-generation call should reference this base before generating a response.

## Edge Cases & Safety Notes
- If a requested topic has no coverage in the knowledge base yet, downstream features must degrade gracefully (say so) rather than generating ungrounded content.

## Implementation Notes
- Third-party sourced content (e.g. licensed question banks) is a separate later concern — see `educational-source-integration.md`. Do not incorporate third-party copyrighted material into this base without confirmed licensing.
