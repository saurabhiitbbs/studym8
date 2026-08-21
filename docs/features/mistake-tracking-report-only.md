# Mistake Tracking (Report Only)

**Phase:** MVP Phase 2, Release Phase 4  
**Depends on:** Practice Question Generator

## Overview
The cheap-first version of the Mistake Bank: logs and classifies mistakes
and lets a student browse them, without the heavier RAG/vector retrieval
system.

## Detailed Behavior
- When a student gets a question wrong, classifies the mistake type: calculation error, misunderstanding the concept, incorrect method, misreading the question, formula mistake, sign error, or algebraic manipulation error.
- Logs each mistake with its classification in a simple, filterable store.
- Student can browse/filter their mistake history (e.g. 'show me my sign errors') as a report — no targeted-practice generation from this data yet, that's the next phase.

## Expected User Flow
1. Student answers a practice question incorrectly.
2. System classifies the mistake type and logs it.
3. Student can later open a mistake report view and filter by type or topic.

## Edge Cases & Safety Notes
- Mistake classification is inherently fuzzy — if the classifier is not confident, fall back to a generic 'incorrect' category rather than forcing a specific wrong label.

## Implementation Notes
- This is deliberately the lightweight version. Do not build vector DB / embedding-based retrieval here — that's `mistake-tracking-ai-tutor-integration.md`'s territory, built on top of this data.
