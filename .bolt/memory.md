# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, schools, admins, investors — each with role-specific menus and route access.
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
- Auth is Firebase Auth + Firebase data; email sending uses a server-side Cloud Function plus an in-app email-sending service. Server-side email dependencies were not installed in the dev environment — install needed before it compiles.
- Registration validates data and analyzes role before creating the auth account; no schoolId required for investors.
- Registration errors map Firebase auth codes to translated messages via locale files; unexpected errors fall back to generic text.
- Ghost-account scenario: an email registered in Firebase Auth stays reserved until sign-in, password reset, or admin deletion of the auth record in Firebase Console.
- Deployment on Netlify behind a secrets-scan env var; Cloud Function changes require separate redeployment.
- One admin per institution is the current architectural assumption; user-management and approval flows key off the logged-in school account's own ID.

### Approved plan: Co-admin support (institutions, e.g. جامعة جدة) — pending implementation

- Introduce a separate institution identity distinct from the main admin's login; co-admin accounts are created and linked to that institution.
- New admin screen inside the institution's user-management page: main admin adds co-admins by name/email (invite/set-password flow) and can view/remove co-admins; removal never touches institution data.
- Refactor all screens that resolve "your institution" via the logged-in account's own ID (Students & Supervisors, reports, investor requests, gallery, entrepreneurship/IP) to use the account's linked institution, so co-admins see identical data.
- Notifications (new registration requests, investor requests) sent to main admin AND co-admins — email system already supports multiple recipients.
- Approval actions work identically from either account.
- Security rules updated from "is this account the institution" to "is this account linked to that institution" — co-admins access only their institution; platform admin keeps superuser access.
- Adding co-admins: main institution admin from their panel; platform admin as fallback from existing user-management screen.
- Verification criteria: main admin unaffected; co-admin sees same institution's data, approves pending students, receives registration emails; co-admin sees only own institution; removal revokes access immediately.
- Implementation note: `.bolt/prompt` governs stack choices (lucide-react icons, no new UI packages unless necessary).

### Firebase Cloud Functions (deployed set)

- `sendNotificationEmail` — callable function sending ALL notification emails; new types (`team_member_added`, `project_approved`) are handled inside it. Requires redeployment.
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

- Co-admin rights scope: assumed FULL parity with main admin — awaiting user confirmation (alternative: view-only/restricted).
- Who adds co-admins: proposed main admin + platform admin as fallback — awaiting user confirmation.
- Assumption: the one-time default-image cleanup was the only retroactive data change needed.
- Whether investor-facing generic pages not being role-locked is intentional — unconfirmed.
- Whether the blocked test email corresponds to a ghost account — resolvable via sign-in, password reset, or Firebase Console.
- New-notification email copy assumed to follow existing style with Arabic/English support.