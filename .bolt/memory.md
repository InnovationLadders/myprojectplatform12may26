# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, schools, admins, and investors — each with role-specific menus and route access.
- Arabic-language interface; audience includes both male and female students — UI copy, defaults, and imagery are gender-inclusive.

## Brand personality & voice

- Neutral, inclusive, production-quality tone; careful to avoid imagery implying gender bias.

## Visual design & UX direction

- Default student avatar: a generic, gender-neutral "person" icon (Lucide-based) everywhere a student has no uploaded photo; fallback also shown when an image fails to load.
- Default project image: `ProjectImage1.jpg` wherever a project lacks a custom image (list, detail page, cards).
- User-uploaded images always take precedence; removing a custom image restores the default, never blank space.
- Role-based navigation: sidebar menu items filtered per role; role-locked routes guard admin-facing pages.

## Decisions, constraints & rationale

- Prior male-only default avatar was exclusionary; replaced with a neutral icon.
- Defaults applied at render time, keeping stored data clean and defaults swappable.
- Persisted old default image URLs on existing records block new defaults — a one-time cleanup strips only old default placeholders, never user-uploaded images.
- Stale deployed build / browser cache can mask changes; hard refresh of the published version may be needed to verify.
- Auth is Firebase Auth + Firebase data. Registration logging exists and surfaces structured diagnostics (role, email, error codes) to the console.
- Known registration UX gap (identified via `auth/email-already-in-use` on an investor signup): the real reason (email already registered) is detected and a proper Arabic message built in logs, but the UI shows only a generic failure message. Fix direction: surface the specific error to the user, and handle "ghost accounts" (auth user exists without profile record) by guiding users to sign in / password reset.
- Registration validates required data and analyzes role before creating the auth account; no schoolId is required for investors.

## Open questions & assumptions

- Assumption: the one-time cleanup of old default image URLs was the only retroactive data change needed.
- Whether investor-facing generic pages not being role-locked is intentional or an oversight — unconfirmed.
- Whether the blocked test email corresponds to a ghost account (auth record without profile) — needs verification via sign-in or password reset.