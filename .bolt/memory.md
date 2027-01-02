# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, institution admins, platform admins, investors — each with role-specific menus and route access.
- Arabic-language interface (with English locale files for i18n); gender-inclusive UI copy, defaults, and imagery.
- Email notification system for key events; correct site domain in email links is "myprojectplatform.com"; pending-activation support link points to `sales@innovationladders.com`.
- KFUPM single sign-on integration exists (SAML-based).
- Institution model: institution is its own identity, distinct from any single account; multiple accounts can link to one institution.
- Intellectual Property feature is active, not a leftover: sidebar links (supervisors/students), landing-page link, students submit projects to IP from project detail pages; admins review via companion "IP Submissions" screen.

## Brand personality & voice

- Neutral, inclusive, production-quality tone; imagery avoids gender bias.

## Visual design & UX direction

- Default student avatar: gender-neutral Lucide "person" icon when no photo or on image load failure.
- Default project image: `ProjectImage1.jpg` when no custom image; uploads take precedence; removing a custom image restores the default, never blank space.
- Role-based navigation: sidebar filtered per role; role-locked route guards for admin pages.
- Inline error box pattern for registration failures with contextual action links embedded.

## Decisions, constraints & rationale

- Neutral default avatar replaced an exclusionary male-only one; defaults applied at render time, keeping stored data clean. One-time cleanup strips old default image placeholders from existing records (never user uploads).
- Auth is Firebase Auth + Firebase data; email sending uses a server-side Cloud Function (`sendNotificationEmail`) plus an in-app email-sending service; server-side changes require separate redeployment.
- Registration validates data and analyzes role before creating the auth account; no schoolId required for investors. Firebase auth error codes map to translated messages via locale files.
- Ghost-account scenario: an email registered in Firebase Auth stays reserved until sign-in, password reset, or admin deletion of the auth record in Firebase Console.
- Deployment on Netlify behind a secrets-scan env var; Cloud Function / security-rule changes require separate redeployment.

### Co-admin scope — REDUCED per user decision

- User chose **promotion-only** path: role change from supervisor to institution admin via the users list, performed by the platform admin or the institution admin (same institution only).
- Dropped for now: invite-new-co-admin-by-email flow and dedicated "Co-admins" management section; can be layered on later.
- Promotion keeps the person's email/password/identity; demotion revokes admin access immediately while preserving their supervisor profile, students, and projects.
- Required enabling change: app resolves "your institution" from an account-to-institution link instead of "account ID == institution ID" (original admin accounts resolve to themselves). Affected screens: students & supervisors list, reports, investor requests, gallery, entrepreneurship/IP.
- Security rules must change from ID-equality to "account linked to that institution"; per-institution isolation preserved, platform admin stays superuser; rules deploy separately from app publish.
- Notifications: registration/investor-request emails go to main admin + promoted admins (email system supports multiple recipients).

### Firestore rules migration — LIVE RULES ARE FULLY OPEN

- Current deployed Firestore rules are test-mode: `allow read, write: if true` for all documents — the entire database is publicly readable/writable.
- Agreed safe rollout plan: publish at a quiet time; smoke-test per role (students list, project page, gallery); likely failure symptom is empty data/permission errors, not data loss; patch per-path if needed.
- Caveat: legacy code paths that relied on open rules may surface errors after tightening; unknown which — surfaces only after tightening.
- Rules publish and Netlify app publish should go live together.
- **IP collection gap (new):** Intellectual Property data has no section in the rules file at all — with today's open rules it should work, so the observed permission error is likely a missing composite index misreported as a generic failure (teacher view needs a two-field index, creatable via the error's Firebase console link). If rules tighten as-is, IP pages go from "errors" to hard-blocked for everyone.
- Before publishing rules, must add an IP section: students read their own submissions, supervisors/institution admins read their students', admins see all, signed-in users can create submissions. Entrepreneurship submissions collection is in the same boat and needs the same addition.
- Decision: keep the IP page — do not remove it.

### Firebase Cloud Functions (deployed set)

- `sendNotificationEmail` — all notification emails; types include pending registration, activation, new project, new chat message (throttled once/day per project), team member added, project approved/activated (emails team + supervisor).
- `deleteUserAccount`, `bulkDeleteUserAccounts`.
- `samlAcs`, `samlMetadata`, `initKfupmSso` — KFUPM SSO/SAML flow.

## Open questions & assumptions

- User has not yet approved publishing the tightened Firestore rules — awaiting go-ahead; pending additions: IP + Entrepreneurship submissions rules sections (prepared but awaiting approval / build-mode switch).
- Whether the IP page still errors after rules fix — if so, create the missing Firestore index.
- Whether investor-facing generic pages not being role-locked is intentional — unconfirmed.
- Whether the blocked test email corresponds to a ghost account — resolvable via sign-in, password reset, or Firebase Console.
- New-notification email copy assumed to follow existing style with Arabic/English support.
- Promote/demote UX assumed as a row action in the users list; not yet visually specified.
- Assumption: the one-time default-image cleanup was the only retroactive data change needed.