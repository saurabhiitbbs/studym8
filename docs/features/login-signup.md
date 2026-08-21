# Login / Signup

**Phase:** Phase 0  
**Depends on:** None (can be built standalone)

## Overview
Authentication entry point for the app, supporting three sign-in options.

## Detailed Behavior
- Supports Google OAuth login.
- Supports Apple OAuth login.
- Supports traditional username and password signup/login.
- On first login, routes the student into Student Onboarding.

## Expected User Flow
1. Student opens the app and selects a login method.
2. Completes the relevant auth flow.
3. New users are routed to Onboarding; returning users go to the dashboard.

## Edge Cases & Safety Notes
- Given this is a minors-focused app, ensure whichever auth provider config is used does not request unnecessary personal data scopes.
- Password-based signup should enforce reasonable minimum password strength.
