# Maths Topic System

**Phase:** MVP Phase 2  
**Depends on:** Core Academic Knowledge Base

## Overview
The structural backbone of Maths content: a topic library that everything
else (tutor, practice questions, quizzes, mistake classification) is
organized around.

## Detailed Behavior
- Provides a structured topic library covering the target year group(s) — e.g. Number, Fractions, Decimals, Percentages, Ratio, Algebra, Equations, Sequences, Geometry, Angles, Area/Perimeter, Probability, Statistics, Graphs, Coordinates, Transformations, Measurement.
- Topic list is adjustable/configurable by year group and curriculum, not hardcoded to one syllabus.
- Each topic includes: explanation content, at least one worked example, and enough structure to support practice question generation at multiple difficulty levels.
- Expands MVP Phase 1's narrow starter set to full coverage for the target year group(s).

## Expected User Flow
1. Not a standalone screen — surfaced through topic pickers in the AI Tutor, Practice Question Generator, and (later) Progress Dashboard.

## Edge Cases & Safety Notes
- Topic taxonomy changes (e.g. adding a new curriculum) should not require rewriting content tied to existing topics — keep topic metadata separate from topic content where possible.
