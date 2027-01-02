# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, schools, admins, and investors — each with role-specific menus and route access.
- Arabic-language interface (with English locale files for i18n); gender-inclusive UI copy, defaults, and imagery.
- Email notification system for key events; correct site domain in email links is "myprojectplatform.com".
- KFUPM single sign-on integration exists (SAML-based).
- Institution admin model: a school account IS the institution admin; everything (students, supervisors, approvals) hangs off that single account's ID. No co-admin support exists.

## Brand personality & voice

- Neutral, inclusive, production-quality tone; imagery avoids gender bias.

## Visual design & UX direction

- Default student avatar: gender-neutral Lucide "person" icon when no photo or on image load failure.
- Default project image: `ProjectImage1.jpg` when no custom image; uploads take precedence; removing a custom image restores the default, never blank space.
- Role-based navigation: sidebar filtered per role; role-locked route guards for admin pages.
- Inline error box pattern for registration failures with contextual action links embedded.
- "Account pending activation" page shows a working support contact link.

## Decisions, constraints & rationale

- Neutral default avatar replaced an exclusionary male-only one; defaults applied at render time, keeping stored data clean.
- One-time cleanup strips old default image placeholders from existing records (never user uploads) so new defaults apply.
- Stale deployed build / browser cache can mask changes; hard refresh of the published version may be needed.
- Auth is Firebase Auth + Firebase data; email sending uses a server-side Cloud Function plus an in-app email-sending service. Server-side email code dependencies were not installed in the dev environment until this session — install needed before it compiles.
- Registration validates data and analyzes role before creating the auth account; no schoolId required for investors.
- Registration errors map Firebase auth codes to translated messages via locale files; unexpected errors fall back to generic text.
- Ghost-account scenario: an email registered in Firebase Auth stays reserved until sign-in, password reset, or admin deletion of the auth record in Firebase Console.
- Deployment on Netlify behind a secrets-scan env var; fixes go live once set and republished. Cloud Function changes require separate redeployment.
- One admin per institution confirmed as architectural: user-management screens and approval flows key off the logged-in school account's own ID. Registering a second person as "school" creates a new empty institution, not a co-admin. Shared-credential login is the only current workaround.
- Possible future feature: co-admin support (linking a second account to the same institution) would touch account linking, user-list/approval screens, navigation, and database security rules — not yet built or requested.

### Firebase Cloud Functions (deployed set)

- `sendNotificationEmail` — callable function that sends ALL notification emails; new email types (`team_member_added`, `project_approved`) are types handled inside it, not separate functions. This is the one requiring redeployment for the new templates.
- `deleteUserAccount` — deletes a user from auth and database.
- `bulkDeleteUserAccounts` — deletes multiple users at once.
- `samlAcs`, `samlMetadata`, `initKfupmSso` — KFUPM SSO/SAML flow.

### Email notifications (all five implemented)

- Pending registration request (admin notified, student notified on activation), new project added (team + supervisor), and new chat message (preview, throttled once/day per project) — pre-existing.
- Student added to a team — emails each newly added student (added-by info + project link button); triggered from both the "add team member" screen and the project-editing student list.
- Supervisor approves/activates a project — emails team members + supervisor, reusing the project-created recipient logic; sent when activation points are awarded.
- Domain fallbacks fixed from "mashroui.com" to "myprojectplatform.com" in app email service and Cloud Function email builder; most links already derive from current site URL.
- Pending-activation support link now points to the displayed address (`sales@innovationladders.com`) instead of a dead fallback.
- Status: app + server-side email code compile cleanly; `sendNotificationEmail` still requires redeployment; app changes await next publish.

## Open questions & assumptions

- Assumption: the one-time default-image cleanup was the only retroactive data change needed.
- Whether investor-facing generic pages not being role-locked is intentional — unconfirmed.
- Whether the blocked test email corresponds to a ghost account — resolvable via sign-in, password reset, or Firebase Console.
- Exact email copy/language for the two new notifications assumed to follow existing email style with Arabic/English support.
- Whether co-admin support is wanted for "جامعة جدة" (second admin identity, scope of rights: full vs. limited) — awaiting user decision; would be a real feature, not a toggle.