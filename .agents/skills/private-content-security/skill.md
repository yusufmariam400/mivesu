Metadata
name
private-content-security
description
Use when implementing or changing authentication, private user content, picture uploads, ownership checks, storage access, privacy controls, or account deletion.
Private Content and Security
Load when
Load automatically when a task touches:
Registration, sign-in, email verification, or password recovery.
Letters, gratitude jars/cards, previews, archives, or account ownership.
Picture uploads, private storage, image retrieval, or file validation.
Account deletion, privacy settings, database access, or access-control rules.
Skip when
Skip for tasks that do not touch accounts, private data, storage, permissions, or security. Do not load just to change unrelated layout or copy.
Instructions
Read the relevant requirements in the PRD before changing code. The PRD is authoritative; this skill explains how to apply its requirements.
Identify whose data is being read, created, changed, or deleted. Treat the authenticated user as the owner, and verify ownership on the server rather than trusting a client-supplied ID.
For database access, follow the approved Supabase and PostgreSQL RLS direction. Keep privileged operations server-side. Never expose the service-role key in browser code.
For pictures, use private storage. Validate the actual file content and size on the server; do not rely only on the file name or browser-provided MIME type. Follow the PRD's accepted formats, size limit, and per-letter picture limit.
Check access at the point where data or an image is retrieved, not only when a screen is displayed. A copied or modified URL or record ID must not bypass ownership checks.
Keep private text and pictures out of notification previews and public assets. Do not introduce public sharing or other excluded features.
Treat deletion as a sensitive action. Follow the PRD's confirmation, account-control, grace-period, and retention requirements. Do not promise deletion from backups unless provider behaviour has been verified.
Test both the permitted owner's access and an unauthorised user's attempt to access the same content. Include attempts using a changed record ID or copied image URL.
If a security decision, provider capability, migration, or permission is unclear, stop and ask the founder. Do not weaken access controls to make a feature work.
Done checklist
Only the authenticated owner can read or change the relevant private content.
Changing an ID or URL does not expose another user's content or pictures.
Private pictures are stored and retrieved using restricted access.
Server-side file validation follows the PRD.
Secrets and privileged keys are not exposed to browser code or committed.
Relevant authorised and unauthorised-access tests pass, or blockers are reported.
No excluded sharing feature or unapproved security change was introduced.
Example
A user copies the URL of a picture in their letter and sends it to another account. Verify that the second account cannot retrieve the picture, even with the exact URL.