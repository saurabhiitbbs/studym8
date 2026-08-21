# Safety and Accuracy (Expanded)

**Phase:** MVP Phase 2, Release Phase 6  
**Depends on:** Student Full Profile Tracking, Mistake Tracking (Report Only)

## Overview
Extends the MVP-level Safety and Accuracy guardrails to cover the new data
surfaces introduced in this release (profile and mistake data), and adds
stronger calculation verification.

## Detailed Behavior
- Extends existing guardrails (show working, flag uncertainty, prevent cheating) to any feature that now surfaces profile or mistake data.
- Checks calculations more rigorously where possible (e.g. cross-verification) given there is now more automated content generation happening (Phase 3 tutor, Phase 3 upload).
- Applies age-appropriate safeguards specifically to newly-exposed data: profile details (class, school, year group) and mistake history must not be exposed or logged beyond what each feature explicitly needs.

## Expected User Flow
1. Cross-cutting — not a standalone screen. Applies automatically wherever profile or mistake data is read or displayed.

## Edge Cases & Safety Notes
- Any new feature built on top of Student Profile or Mistake Tracking should be checked against this doc before shipping, not just against its own feature spec.
