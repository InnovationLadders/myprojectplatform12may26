# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, schools, admins, and investors — each with role-specific menus and route access.
- Arabic-language interface (with English locale files for i18n); audience includes both male and female students — UI copy, defaults, and imagery are gender-inclusive.
- Email notification system exists for key events; the domain "myprojectplatform.com" is the correct site domain in email links (not "mashroui.com").

## Brand personality & voice

- Neutral, inclusive, production-quality tone; careful to avoid imagery implying gender bias.

## Visual design & UX direction

- Default student avatar: generic, gender-neutral "person" icon (Lucide-based) when no photo; fallback also shown on image load failure.
- Default project image: `ProjectImage1.jpg` where a project lacks a custom image; user uploads always take precedence, and removing a custom image restores the default, never blank space.
- Role-based navigation: sidebar items filtered per role; role-locked routes guard admin-facing pages.
- Inline error box pattern for registration failures; contextual action links (e.g., "Go to sign in") embedded directly in the error box.
- "Account pending activation" page shows a support contact link.

## Decisions, constraints & rationale

- Prior male-only default avatar was exclusionary; replaced with a neutral icon. Defaults applied at render time, keeping stored data clean and swappable.
- Persisted old default image URLs on existing records block new defaults — a one-time cleanup strips only old default placeholders, never user-uploaded images.
- Stale deployed build / browser cache can mask changes; hard refresh of the published version may be needed to verify.
- Auth is Firebase Auth + Firebase data; email sending uses a server-side Cloud Function plus an in-app email-sending service.
- Registration validates required data and analyzes role before creating the auth account; no schoolId required for investors.
- Registration error UX maps Firebase auth error codes to translated (Arabic/English) messages via locale files; only unexpected errors fall back to generic text.
- Ghost-account scenario: an email registered in Firebase Auth stays reserved until sign-in, password reset, or admin deletion of the auth record in Firebase Console.
- Deployment is on Netlify behind a secrets-scan env var; fixes only go live once set and republished. Cloud Function changes require separate redeployment.

### Email notification coverage (audited)

- Implemented: pending registration request (admin notified on new student awaiting approval; student notified on activation); new project added (emails team members + supervisor with project link); new chat message (email to other members with preview, throttled to once per day per project to avoid flooding).
- Not implemented (planned): student added to a team — must trigger from both the "add team member" screen and the project editing screen's student list; supervisor approves/activates a project — should email team members + supervisor, reusing the recipient-gathering logic of the "project created" email.
- Email quick links: hardcoded "mashroui.com" fallbacks must be replaced with "myprojectplatform.com" in the app email service, the server-side Cloud Function email builder, and the pending-activation support link. Most links already derive from the current site URL, so these are fallback fixes only.
- Existing students get reward points on project activation but no notification (motivating the approval email).

## Open questions & assumptions

- Assumption: the one-time cleanup of old default image URLs was the only retroactive data change needed.
- Whether investor-facing generic pages not being role-locked is intentional or an oversight — unconfirmed.
- Whether the blocked test email corresponds to a ghost account (auth record without profile) — resolvable via sign-in, password reset, or Firebase Console inspection.
- Exact email copy/language for the two new notifications (student-added, project-approved) not yet specified — assumed to follow existing email style with Arabic/English support.