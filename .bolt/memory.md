# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, schools, admins, investors — each with role-specific menus and route access.
- Arabic-language interface (with English locale files for i18n); gender-inclusive UI copy, defaults, and imagery.
- Email notification system for key events; correct site domain in email links is "myprojectplatform.com".
- KFUPM single sign-on integration exists (SAML-based).
- Institution model: originally a school account WAS the institution admin; co-admin support planned so multiple accounts can link to one institution identity (e.g., جامعة جدة).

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
- Auth is Firebase Auth + Firebase data; email sending uses a server-side Cloud Function plus an in-app email-sending service. Server-side email dependencies were not installed in the dev environment — install needed before it compiles.
- Registration validates data and analyzes role before creating the auth account; no schoolId required for investors.
- Registration errors map Firebase auth codes to translated messages via locale files; unexpected errors fall back to generic text.
- Ghost-account scenario: an email registered in Firebase Auth stays reserved until sign-in, password reset, or admin deletion of the auth record in Firebase Console.
- Deployment on Netlify behind a secrets-scan env var; Cloud Function / security-rule changes require separate redeployment.

### Approved plan: Co-admin support — CONFIRMED, pending implementation

User confirmed the two open scope questions:
- Co-admin rights: **FULL parity** with the main institution admin (students, supervisors, approvals, investor requests, gallery, reports, entrepreneurship/IP, customization).
- Who can add co-admins: **both the platform admin and the main institution admin**.

Plan details:
- Separate institution identity distinct from the main admin's login; co-admin accounts created and linked to that institution.
- Main admin's user-management page gets a "Co-admins" section: add by name/email (invite/set-password email flow), view, remove; removal never touches institution data and revokes access immediately.
- Platform admin adds/removes co-admins for any institution from the existing admin user-management screen (fallback path).
- Refactor all screens resolving "your institution" via the logged-in account's own ID (Students & Supervisors, reports, investor requests, gallery, entrepreneurship/IP, project visibility) to use the account's linked institution.
- Registration/investor-request notification emails go to main admin AND all co-admins (email system supports multiple recipients).
- Security rules change from "is this account the institution" to "is this account linked to that institution"; co-admins access only their institution; platform admin keeps superuser access. Rules deployment required separately from app publish.
- Verification: main admin unaffected; co-admin sees only own institution's data, approves a test student, receives registration emails; removal blocks access immediately.
- Note: `.bolt/prompt` governs stack choices (lucide-react icons, no new UI packages unless necessary).

### Firebase Cloud Functions (deployed set)

- `sendNotificationEmail` — callable function sending ALL notification emails; new types (`team_member_added`, `project_approved`) handled inside it. Requires redeployment for changes.
- `deleteUserAccount`, `bulkDeleteUserAccounts` — user deletion (single/bulk).
- `samlAcs`, `samlMetadata`, `initKfupmSso` — KFUPM SSO/SAML flow.

### Email notifications (all five implemented)

- Pending registration request (admin notified, student notified on activation), new project added, new chat message (throttled once/day per project) — pre-existing.
- Student added to a team — emails each newly added student; triggered from "add team member" screen and project-editing student list.
- Supervisor approves/activates a project — emails team members + supervisor; sent when activation points awarded.
- Domain fallbacks fixed from "mashroui.com" to "myprojectplatform.com" in app email service and Cloud Function email builder.
- Pending-activation support link points to `sales@innovationladders.com`.
- Status: app + server-side email code compile cleanly; `sendNotificationEmail` requires redeployment; app changes await next publish.

## Open questions & assumptions

- Assumption: the one-time default-image cleanup was the only retroactive data change needed.
- Whether investor-facing generic pages not being role-locked is intentional — unconfirmed.
- Whether the blocked test email corresponds to a ghost account — resolvable via sign-in, password reset, or Firebase Console.
- New-notification email copy assumed to follow existing style with Arabic/English support.