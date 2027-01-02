# Project memory

## Product intent & audience

- Vite + React + Tailwind platform for managing students and projects: student lists, project cards, project detail pages, team members, project creation flow.
- Multiple roles: students, supervisors, institution admins, platform admins, investors — each with role-specific menus and route access.
- Arabic-language interface (with English locale files for i18n); gender-inclusive UI copy, defaults, and imagery.
- Email notification system for key events; email link domain is "myprojectplatform.com"; pending-activation support link points to `sales@innovationladders.com`.
- KFUPM single sign-on integration exists (SAML-based).
- Institution is its own identity, distinct from any single account; multiple accounts can link to one institution.
- Intellectual Property feature is active: sidebar links, landing-page link, students submit from project detail pages; admins review via companion "IP Submissions" screen. Decision: keep the IP page.

## Brand personality & voice

- Neutral, inclusive, production-quality tone; imagery avoids gender bias.

## Visual design & UX direction

- Default student avatar: gender-neutral Lucide "person" icon on missing photo or load failure.
- Default project image: `ProjectImage1.jpg` when no custom image; removing a custom image restores the default, never blank space.
- Role-based navigation: sidebar filtered per role; role-locked route guards for admin pages.
- Inline error box pattern for registration failures with contextual action links embedded.

## Decisions, constraints & rationale

- Neutral default avatar replaced an exclusionary male-only one; defaults applied at render time; one-time cleanup strips old default image placeholders (never user uploads).
- Auth is Firebase Auth + Firebase data; emails use server-side Cloud Function (`sendNotificationEmail`) plus an in-app email-sending service; server-side changes require separate redeployment.
- Registration validates data and analyzes role before creating the auth account; no schoolId for investors. Firebase auth error codes map to translated messages via locale files.
- Ghost-account scenario: an email registered in Firebase Auth stays reserved until sign-in, password reset, or admin deletion of the auth record in Firebase Console.
- Deployed on Netlify behind a secrets-scan env var.

### Co-admin scope — REDUCED per user decision

- **Promotion-only** path: role change from supervisor to institution admin via the users list, by platform admin or same-institution institution admin. Invite-by-email and dedicated "Co-admins" section dropped for now.
- Promotion keeps email/password/identity; demotion revokes admin access immediately while preserving supervisor profile, students, and projects.
- Enabling change: "your institution" resolves via account-to-institution link, not ID equality. Affected screens: students & supervisors list, reports, investor requests, gallery, entrepreneurship/IP.
- Security rules use "account linked to that institution" instead of ID equality; per-institution isolation preserved; platform admin stays superuser.
- Notifications: registration/investor-request emails go to main admin + promoted admins (multi-recipient supported).

### Firestore rules — TIGHTENED RULES NOW LIVE; user-record admin gap patched

- Rules were published (confirmed by live "Missing or insufficient permissions" errors replacing fully open access).
- Rules cover **every collection**, including five that previously had none: IP submissions, Entrepreneurship submissions, activities, points_config, admin_notifications.
  - IP & Entrepreneurship: students read own submissions, supervisors their students', institution admins their institution's, admins all; approve/reject limited to admins/institution admins.
  - Activities, admin notifications, points config: narrow access matching actual app usage.
- Post-publish gap found and fixed in rules file: user delete from users page fell back from Cloud Function to direct browser write, but rules only let users edit their **own** profile — no admin write access to user records.
  - Fix: platform admin can manage any user record (edit, approve, activate/deactivate, delete); institution admins can manage only users linked to their own institution. Typecheck/build pass; awaiting republish of this patch.
  - Same gap also blocked admin editing and status changes on the users page.

### Firebase Cloud Functions (deployed set)

- `sendNotificationEmail` — pending registration, activation, new project, new chat message (throttled once/day per project), team member added, project approved/activated (emails team + supervisor).
- `deleteUserAccount`, `bulkDeleteUserAccounts`.
- `samlAcs`, `samlMetadata`, `initKfupmSso` — KFUPM SSO/SAML flow.

## Open questions & assumptions

- User must republish the patched rules (adds admin write to user records) and retry the delete; verify it succeeds.
- If other admin actions show permissions errors after republish, each error points to a specific rule to allow precisely.
- If IP page still errors → create the missing two-field Firestore composite index via the error's console link.
- Whether investor-facing generic pages not being role-locked is intentional — unconfirmed.
- Whether the blocked test email corresponds to a ghost account — resolvable via sign-in, password reset, or Firebase Console.
- New-notification email copy assumed to follow existing style with Arabic/English support.
- Promote/demote UX assumed as a row action in the users list; not yet visually specified.
- Assumption: the one-time default-image cleanup was the only retroactive data change needed.
- Watch for legacy code paths that relied on open rules surfacing unknown errors now that rules are live.