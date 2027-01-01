# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, schools, admins, and investors — each with role-specific menus and route access.
- Arabic-language interface (with English locale files for i18n); audience includes both male and female students — UI copy, defaults, and imagery are gender-inclusive.

## Brand personality & voice

- Neutral, inclusive, production-quality tone; careful to avoid imagery implying gender bias.

## Visual design & UX direction

- Default student avatar: a generic, gender-neutral "person" icon (Lucide-based) wherever a student has no uploaded photo; fallback also shown on image load failure.
- Default project image: `ProjectImage1.jpg` wherever a project lacks a custom image (list, detail, cards).
- User-uploaded images always take precedence; removing a custom image restores the default, never blank space.
- Role-based navigation: sidebar items filtered per role; role-locked routes guard admin-facing pages.
- Inline error box pattern for registration failures; contextual action links (e.g., "Go to sign in") embedded directly in the error box.

## Decisions, constraints & rationale

- Prior male-only default avatar was exclusionary; replaced with a neutral icon.
- Defaults applied at render time, keeping stored data clean and defaults swappable.
- Persisted old default image URLs on existing records block new defaults — a one-time cleanup strips only old default placeholders, never user-uploaded images.
- Stale deployed build / browser cache can mask changes; hard refresh of the published version may be needed to verify.
- Auth is Firebase Auth + Firebase data. Registration logs structured diagnostics (role, email, error codes) to the console.
- Registration validates required data and analyzes role before creating the auth account; no schoolId required for investors.
- Registration error UX fixed: auth layer attaches error codes (`auth/email-already-in-use`, weak password, invalid email, network) which the form maps to specific translated (Arabic/English) messages via locale files; only unexpected errors fall back to generic text. Already-registered case includes a "Go to sign in" link.
- An email already registered in Firebase Auth stays reserved until sign-in, password reset, or admin deletion of the auth record in Firebase Console ("ghost account" scenario: auth user without profile record).
- Deployment is on Netlify behind a secrets-scan env var; fixes only go live once that env var is set and the app is republished.

## Open questions & assumptions

- Assumption: the one-time cleanup of old default image URLs was the only retroactive data change needed.
- Whether investor-facing generic pages not being role-locked is intentional or an oversight — unconfirmed.
- Whether the blocked test email corresponds to a ghost account (auth record without profile) — resolvable via sign-in, password reset, or Firebase Console inspection.