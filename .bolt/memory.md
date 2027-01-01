# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, schools, admins, and investors — each with role-specific menus and route access.
- Arabic-language interface; audience includes both male and female students — UI copy, defaults, and imagery are gender-inclusive.

## Brand personality & voice

- Neutral, inclusive, production-quality tone; careful to avoid imagery implying gender bias.

## Visual design & UX direction

- Default student avatar: a generic, gender-neutral "person" icon (Lucide-based) everywhere a student has no uploaded photo (lists, cards, team members); fallback also shown when an image fails to load.
- Default project image: `ProjectImage1.jpg` used wherever a project lacks a custom image (list, detail page, cards).
- User-uploaded images always take precedence; removing a custom image should restore the default, never leave blank space.
- Editing screen: deleting a project image should surface the new default rather than an empty placeholder.
- Role-based navigation: sidebar menu items are filtered per role; role-locked routes guard admin-facing pages.

## Decisions, constraints & rationale

- Prior male-only default avatar was exclusionary; replaced with a neutral icon.
- Defaults are applied at render time, keeping stored data clean and defaults swappable.
- Persisted old default image URLs on existing students/projects block the new defaults — a one-time data cleanup was planned that strips only old default placeholders from records, never user-uploaded images.
- Stale deployed build / browser cache can mask changes; full page reload or hard refresh of the published version may be needed to verify.

## Open questions & assumptions

- Assumption: the one-time cleanup of old default image URLs was the only retroactive data change needed; uploaded data otherwise untouched.
- Generic pages not being role-locked for investors may be intentional or an oversight — not yet confirmed.