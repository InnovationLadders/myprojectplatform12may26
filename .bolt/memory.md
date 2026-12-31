# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Arabic-language interface; audience includes both male and female students — UI copy, defaults, and imagery are gender-inclusive.

## Brand personality & voice

- Neutral, inclusive, production-quality tone; careful to avoid imagery implying gender bias.

## Visual design & UX direction

- Default student avatar: a generic, gender-neutral "person" icon (Lucide-based) everywhere a student has no uploaded photo (lists, cards, team members); fallback also shown when an image fails to load.
- Default project image: `ProjectImage1.jpg` used wherever a project lacks a custom image (list, detail page, cards).
- User-uploaded images always take precedence; removing a custom image should restore the default, never leave blank space.
- Editing screen: deleting a project image should surface the new default rather than an empty placeholder.

## Decisions, constraints & rationale

- Prior male-only default avatar was exclusionary; replaced with a neutral icon.
- Defaults are applied at render time, keeping stored data clean and defaults swappable.
- Persisted old default image URLs on existing students/projects block the new defaults — user confirmed they haven't changed visually. Resolution: a one-time data cleanup that strips only old default placeholders from records, never user-uploaded images. Removal of image links makes the new defaults appear for both existing and new items.
- Stale deployed build / browser cache can also mask changes; full page reload or hard refresh of the published version may be needed to verify.

## Open questions & assumptions

- Awaiting user confirmation before running the cleanup: remove only old default images while preserving all genuinely uploaded photos (the safe option).
- Assumption: no other retroactive changes needed beyond stripping old default URLs; uploaded data otherwise untouched.