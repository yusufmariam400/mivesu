# Mivesu — Product Requirements Document

**Version:** 0.3  
**Date:** 2 December 2026  
**Product owner:** Founder / Product Owner  
**Platform:** Responsive web application  
**Initial language:** English  
**Status:** Harmonised after document ownership and conflict audit; approved product scope and class-project technical decisions retained

---

# Layer One: Product snapshot

## 1.1 Product overview

**Product name:** Mivesu

**Short description:** Mivesu is a digital space where people create, personalise, preserve and revisit meaningful experiences for themselves.

Mivesu should make personal experiences feel more immersive and memorable than ordinary digital notes or documents. Its intended character is warm, inviting, nostalgic, playful and expressive.

Mivesu is not a social network, messaging application or generic storage platform. Its central purpose is helping people create and revisit things that hold personal meaning.

The MVP contains exactly two experiences:

1. Letter to Yourself.
2. Gratitude Jar.

Both use a shared foundation for accounts, dashboard, private content, storage, saving and notifications.

## 1.2 Problem statement

People have meaningful thoughts, memories, personal reflections and things they want to remember. They currently use different tools such as physical journals, notes applications, documents, photographs and messaging applications to preserve them.

Those tools can be disconnected and may not provide a dedicated, enjoyable way to create and revisit meaningful personal experiences. Creating something visually personal can also require multiple applications.

Mivesu brings the two initial activities into one dedicated digital environment where creating and revisiting personal experiences feels intentional and enjoyable.

## 1.3 Product goals and success measures

| Goal | Target | Measurement definition | Status |
|---|---|---|---|
| Acquire an initial user base | 5,001–10,000 registered users within six months of launch | Count of registered accounts. The reporting definition must state whether unverified accounts are included. | Founder-selected ambition; measurement detail to confirm |
| Encourage first-time creation | 60% of eligible verified users complete and save their first Letter to Yourself | Number of eligible verified users with a first completed letter divided by the eligible verified-user cohort. An unfinished draft does not count. | Founder-approved target; validate after launch |
| Create meaningful future engagement | Increase the number of scheduled letters opened after their opening date | Count and percentage of scheduled letters opened after they become available. | Product goal; baseline to establish after launch |
| Encourage discovery | Give users a simple way to invite someone to discover Mivesu | Count of general Mivesu invitation links copied or shared. The invitation opens the public Mivesu landing page and never grants access to a letter or jar. | Included in MVP |
| Encourage repeat use | Establish recurring use of available experiences | Monthly returning users and users who create more than one experience over time. | Product goal; baseline to establish after launch |

**Metric definitions:**
- A registered user for the six-month acquisition goal is an account created with a valid email address. Report verified and unverified accounts separately so the number is not misleading.
- The first-letter completion rate uses email-verified accounts that have had a reasonable opportunity to use the product as its denominator. The analytics report must state the exact cohort and time window.
- A completed first letter means a letter that the user has saved and explicitly marked as complete/ready. An unfinished draft does not count.
- The first-letter completion target is 60%. This is a product target accepted for the MVP, not a guaranteed outcome.

The 5,001–10,000 six-month range is a founder-selected business ambition, not a guaranteed outcome.

## 1.4 Core product principles

1. **Personal meaning first:** Experiences should feel personal rather than generic.
2. **Immersive creation:** Users should feel they are creating something meaningful, not simply filling out a form.
3. **Privacy by default:** Personal content belongs to its creator.
4. **Simplicity:** Users should understand how to create and revisit experiences without unnecessary complexity.
5. **Visual expression:** Personalisation should make each experience feel like the user's own.
6. **Preserve the user's voice:** Mivesu must not replace personal expression with generated writing in the MVP.
7. **Build only what is ready:** Only available experiences should appear as active choices.

## 1.5 MVP definition

The MVP includes:

- Registration, sign-in, email verification and password recovery.
- Dashboard and selection between the two available experiences.
- Letter to Yourself.
- Gratitude Jar.
- Private storage and ownership controls for personal content.
- Curated personalisation for letters.
- Saving, editing, archiving and deletion of eligible content.
- Scheduled letter opening, three-day reminder and opening notifications.
- Account, privacy and deletion controls.
- A general invitation link to the public Mivesu landing page.
- Responsive web experience for mobile, desktop and tablet browsers.

The MVP does not include future experience categories, AI-assisted writing, audio/video, collaboration, private-experience sharing, paid subscriptions or native mobile applications.

---

# Layer Two: Target users

## 2.1 Primary audience

Mivesu is intended for people who actively want a more intentional and expressive way to create and revisit private personal experiences, including personal letters and gratitude reflections.

The audience is global. English is the initial language.

The MVP supports people using smartphones, laptops and tablets.

**Research status:** The personas below are working hypotheses, not confirmed research participants. Exact demographic profiles and data budgets have not been validated. Do not treat assumptions as research findings. For planning, design for people who may rely on mobile data and intermittent connections; do not assume unlimited or high-speed access.

## 2.2 User personas

### Persona 1 — The reflective journaler

**Profile:** A person who enjoys journaling and self-reflection and wants a dedicated place to write things down and revisit them.

- **Primary motivation:** Personal reflection and meaningful writing.
- **Device:** Primarily smartphone; may also use a laptop.
- **Data/connectivity assumption:** May rely on a limited mobile data plan or intermittent connection; the product must communicate save and sync status clearly.
- **Frustrations:**
  - Ordinary notes applications feel generic.
  - Physical journals can be difficult to organise and revisit.
  - Digital writing can feel less personal than a physical letter.
- **Relevant MVP experience:** Letter to Yourself.

### Persona 2 — The gratitude-oriented user

**Profile:** A person who wants to appreciate everyday moments and preserve things they are grateful for.

- **Primary motivation:** Gratitude and self-appreciation.
- **Device:** Smartphone, laptop or tablet.
- **Data/connectivity assumption:** May rely on a limited mobile data plan or intermittent connection.
- **Frustrations:**
  - Gratitude notes can become scattered across applications.
  - Ordinary notes may not provide an enjoyable visual experience.
  - It can be difficult to revisit earlier reflections.
- **Relevant MVP experience:** Gratitude Jar.

### Persona 3 — The personal-experience enthusiast

**Profile:** A person who enjoys personalised digital experiences and wants meaningful things to feel special rather than generic.

- **Primary motivation:** Creating memorable and visually expressive experiences.
- **Device:** Smartphone, laptop or tablet.
- **Data/connectivity assumption:** May use mobile data with variable speed and availability; the product must tolerate interruptions.
- **Frustrations:**
  - Creating attractive personal content can require several tools.
  - Personal content can be scattered across platforms.
  - Many platforms are not designed around immersive personal creation.
- **Relevant MVP experiences:** Letter to Yourself and Gratitude Jar.

**Scope note:** Creating experiences as gifts for other people is future direction, not an MVP requirement.

## 2.3 User journey — creating and opening a future letter

This journey describes user actions, emotions and frustrations.

| Stage | User action | Likely emotion | Potential frustration | Product response |
|---|---|---|---|---|
| Discovery | Discovers Mivesu | Curiosity | Does not understand what makes it different | Explain the two available experiences with clear examples. |
| Registration | Creates an account | Interest and anticipation | Lengthy or confusing registration | Keep registration straightforward and explain verification. |
| Dashboard | Sees available experiences | Excitement | Too many unavailable options or unclear choices | Show only Letter to Yourself and Gratitude Jar as available experiences. |
| Creation | Starts a letter and writes | Reflection and engagement | Does not know what to write | Offer optional predefined prompts; allow free writing. |
| Personalisation | Adds pictures and customises the letter | Enjoyment and ownership | Confusing controls or fear of losing writing | Provide a bounded, previewable set of visual choices. |
| Scheduling | Chooses immediate availability or a future opening date | Anticipation | Unclear opening rule | Display the selected date and explain when the letter becomes available. |
| Saving | Saves or pauses work | Reassurance | Fear of losing personal writing | Show accurate save/sync status and preserve recoverable work. |
| Waiting | Returns to normal life | Anticipation | Forgets the scheduled letter | Send the three-day reminder and opening notification. |
| Opening | Opens the letter when available | Nostalgia, happiness and reflection | Email delivery fails | Make the letter available in the account independently of email delivery. |
| Revisiting | Returns to the letter | Comfort and satisfaction | Cannot find previous letters | Keep opened letters accessible from the account until archived or deleted. |

## 2.4 User journey — adding to a Gratitude Jar

| Stage | User action | Likely emotion | Potential frustration | Product response |
|---|---|---|---|---|
| Discovery | Notices Gratitude Jar on the dashboard | Curiosity | Does not know what a jar is for | Explain that it is a personal place to save things they appreciate. |
| First use | Creates and names a jar | Ownership | Unsure what to write | Offer optional prompts without requiring them. |
| Adding a card | Writes and saves a gratitude note | Calm and appreciation | Worries the note may disappear | Confirm saving only after the server confirms it. |
| Returning | Opens the jar again later | Familiarity | Cannot find an earlier note | Keep saved cards organised in the jar and easy to revisit. |
| Reflection | Opens an older card | Warmth and reflection | The experience feels like an ordinary list | Present cards in a recognisable jar experience while keeping the content easy to read. |

## 2.5 User flow — creating a letter

This is a sequence of steps only.

1. Visit Mivesu.
2. Register or sign in.
3. Verify email when required.
4. Open the dashboard.
5. Select Letter to Yourself.
6. Give the letter a title.
7. Choose an optional predefined writing prompt or begin free writing.
8. Write the letter.
9. Upload up to five pictures.
10. Arrange pictures using the available letter presentation controls.
11. Choose from the available themes, fonts, colours and backgrounds.
12. Preview the letter.
13. Choose immediate availability or a future opening date.
14. Save the letter.
15. Return to the dashboard.
16. Reopen and edit the letter if it remains eligible for editing.
17. Open the letter when it becomes available.

## 2.6 User flow — creating and revisiting a gratitude jar

1. Sign in.
2. Open the dashboard.
3. Select Gratitude Jar.
4. Create and name a jar.
5. Add a gratitude card.
6. Write a gratitude note or use an optional prompt.
7. Save the card.
8. View the saved card as part of the jar presentation.
9. Add more cards over time.
10. Open and revisit existing cards.

There is no fixed product-imposed count of gratitude notes/cards. Reasonable service and storage limits may apply and must be explained if they affect the user. The MVP provides one personal jar per user. Multiple jars may be considered as a future enhancement.

## 2.7 Device and connectivity requirements

Mivesu must support:

- Mobile browsers.
- Desktop browsers.
- Tablet browsers.
- Responsive layouts across supported screen sizes and orientations.
- Users with varying connectivity, including temporary network interruptions.

**Browser support:** Target the current stable releases of Chrome, Safari, Firefox and Edge, including their mainstream mobile versions. Test the primary journeys in current stable Chrome and Safari, and run additional browser checks where available. Do not invent support for obsolete browser versions.

---

# Layer Three: Scope and features

## 3.1 MVP scope

### Included

- Registration, sign-in, email verification and password recovery.
- Dashboard and experience selection.
- Letter to Yourself.
- Gratitude Jar.
- Optional predefined prompts.
- Letter titles and free writing.
- Up to five pictures per letter.
- Picture arrangement using predefined layouts, including add, remove, reorder and positioning controls.
- Curated letter themes, fonts, colours and backgrounds.
- Immediate or scheduled letter availability.
- Automatic saving and draft recovery.
- Editing eligible letters.
- Three-day reminders and opening-date notifications.
- Archive and deletion of eligible content.
- Private content access and account controls.

### Excluded from the MVP

- Birthday experiences.
- Separate personal milestone experiences.
- Separate personal growth experiences.
- General memory collections.
- Yearly recaps.
- AI-assisted writing or automatic rewriting.
- Audio and video.
- Collaborative experiences.
- Sharing private letters or jars through public/shared links.
- Recipient accounts or recipient-specific experiences.
- Paid subscriptions and premium plans.
- Native Android and iOS applications.
- Creating experiences as gifts for other people.

A general invitation to discover Mivesu is included in the MVP. It links only to the public Mivesu landing page. It does not share a user's letter, jar, card or pictures, and it does not create a referral reward.

## 3.2 Priorities

- **Must have:** Required for the first usable release.
- **Should have:** Important, but may follow the essential experience if delivery constraints require it.
- **Later:** Outside the MVP.

## 3.3 MVP feature requirements

### A. Accounts and authentication

| Feature | Priority | Description | Done when |
|---|---|---|---|
| Registration | Must have | Allow a person to create a Mivesu account. | A person can submit valid registration details, receive the required verification message and have an account created. |
| Email verification | Must have | Confirm control of the registration email address. | A valid verification action marks the account verified; an expired or invalid action produces a clear recovery message. |
| Sign-in | Must have | Allow an existing user to access their account. | A registered user with valid credentials reaches their own dashboard; invalid credentials do not reveal private account content. |
| Password recovery | Must have | Allow a user to request a password reset by email. | The user can request a reset; an expired or invalid link explains how to request another. |
| Password reset | Must have | Allow a user to set a new password through a valid reset process. | A valid reset action changes the password; the reset link cannot be reused after successful use. |
| Account settings | Must have | Let users manage their email address, password and notification preferences, and access privacy/account deletion controls. | Each setting can be viewed and changed through a clearly labelled action; successful changes are confirmed and invalid changes show a useful error. |

### B. Dashboard and navigation

| Feature | Priority | Description | Done when |
|---|---|---|---|
| Dashboard | Must have | Provide the main authenticated home screen. | After sign-in, the user can see the two available experiences and access their saved content. |
| Experience selection | Must have | Show Letter to Yourself and Gratitude Jar as the available MVP experiences. | Both experiences open from the dashboard; excluded future categories are not shown as active choices. |
| Saved content access | Must have | Help users find their existing letters and gratitude jars/cards. | A user can locate and reopen their saved content from the dashboard or its clearly labelled destination. |
| Archive | Must have | Provide access to content the user has archived. | Archived letters are removed from the active list and can be found in Archive; only their owner can access them. |
| Primary navigation | Must have | Allow users to move between dashboard, experiences, archive and settings. | Every primary destination is reachable, and navigating away does not discard confirmed saved work. |
| Empty states | Must have | Explain what to do when a user has no letters, jars or cards yet. | Each empty content area explains that it is empty and provides a clear action to create the relevant experience. |

### C. Letter to Yourself

| Feature | Priority | Description | Done when |
|---|---|---|---|
| Create letter | Must have | Start a new personal letter. | A signed-in user can start a letter and reach the editor. |
| Letter title | Must have | Give a letter a personal title. | The user can enter and save a title and sees it when reopening the letter. |
| Writing prompts | Must have | Offer predefined prompts without forcing their use. | Users can select a prompt or write without one. |
| Letter editor | Must have | Allow users to write and edit personal content. | Text can be entered, saved, reopened and edited without unintended loss of confirmed saved content. |
| Picture upload | Must have | Allow up to five pictures in one letter. Accept JPEG, PNG and WebP images up to 10 MB each. | The user can upload no more than five accepted pictures; unsupported formats and files over 10 MB are rejected with a clear explanation. Validation occurs on the server as well as in the interface. |
| Picture management | Must have | Let users manage the pictures attached to a letter. | The user can view and remove an attached picture; failed uploads can be retried individually without re-uploading successful files. |
| Picture arrangement | Must have | Let users add, remove, reorder and position pictures within a small set of predefined letter layouts. Advanced free-form design controls are outside the MVP. | The user can add, remove and reorder pictures, choose from the predefined layouts and position pictures within the allowed layout areas. The preview reflects the saved arrangement. |
| Visual customisation | Must have | Offer a curated selection of themes, fonts, colours and backgrounds. | The user can preview and change available choices; changing appearance does not remove written content or uploaded pictures. The exact catalogue is a design decision. |
| Preview | Must have | Show the letter's intended presentation before saving. | Preview reflects the current writing, uploaded pictures and selected appearance. |
| Immediate availability | Must have | Make a letter available immediately after it is saved without a future opening date. | The owner can open the saved letter immediately after the save is confirmed. |
| Scheduled opening | Must have | Allow the user to choose a future opening date. | The chosen date and the user's timezone at scheduling are saved. The letter opens at 00:00 at the start of that date in the saved timezone. The saved timezone does not silently change if the user later travels or changes device settings. |
| Pre-opening editing | Must have | Allow the creator to edit the written content before the scheduled date. | The owner can edit eligible written content before opening; the updated content is saved and the opening date remains unchanged unless the owner changes it. |
| Automatic saving | Must have | Preserve unfinished letter work as the user creates it. | The interface shows “Saving”, “Saved” only after server confirmation, or “Offline — changes waiting to sync”. A confirmed save can be reopened after reload or sign-in on another device. |
| Draft recovery | Must have | Recover locally available unsynchronised changes after an interruption where technically possible. | If the connection fails, the user sees the sync state; when connection returns the application attempts to sync; unresolved conflicts are shown with a recovery action and no silent overwrite. |
| One unfinished letter at a time | Must have | Allow one unfinished in-progress letter draft at a time. Previously saved, scheduled and opened letters remain accessible and do not count as unfinished drafts. | If a user already has an unfinished draft, choosing to create another takes them to that draft or asks them to finish, save or discard it first. Saved, scheduled and opened letters remain accessible. |
| Three-day reminder | Must have | Remind the user three days before a scheduled opening date. | An eligible scheduled letter triggers one reminder at the defined interval; delivery failure does not change the letter's opening availability. |
| Opening notification | Must have | Notify the user when a letter becomes available. | An in-app notification is created on the opening date and email delivery is attempted. Notification text does not include the letter's private content or pictures. |
| Permanent access after opening | Must have | Keep opened letters accessible to their owner after the opening date. | The owner can reopen the letter after its opening date until they archive or delete it. |
| Archive letter | Must have | Let the owner move a letter out of the active list without deleting it. | The letter appears in Archive and remains accessible only to its owner. |
| Delete letter | Must have | Let the owner delete a letter after clear confirmation. | The user sees what deletion means, confirms the action, and the deleted letter is no longer accessible through normal account views. Any recovery/retention behaviour must match the approved deletion policy. |

### D. Gratitude Jar

| Feature | Priority | Description | Done when |
|---|---|---|---|
| Create jar | Must have | Provide one personal Gratitude Jar per user in the MVP. | A user can create and name one jar. The product does not offer a create-another-jar action in the MVP. |
| Name jar | Must have | Allow the user to give the jar a personal name. | The chosen name is displayed when the jar is reopened. |
| Add gratitude card | Must have | Allow the user to write an individual gratitude note. | The user can create and save a card and see it in the jar. |
| Optional prompts | Should have | Provide predefined prompts for gratitude writing. | The user can select a prompt or write without one. |
| Jar presentation | Must have | Visually represent saved cards as part of a recognisable jar experience. | Saved cards appear in the jar presentation and can be selected. The exact visual treatment is defined in design, not this PRD. |
| Revisit cards | Must have | Allow the user to open and read previously saved cards. | Selecting a card displays its saved content to its owner. |
| Add cards over time | Must have | Allow the user to keep adding gratitude cards without a fixed product-imposed count. | Existing cards remain accessible when additional cards are added; reasonable service/storage limits are communicated if they affect use. |
| Private access | Must have | Keep jars and cards private to their owner. | An unauthorised account cannot view or modify a jar or its cards. |
| Card media scope | Must have | Gratitude Jar cards are text-only in the MVP. Picture, audio and video attachments are outside the MVP. | The card editor accepts text and optional prompts only; it does not display image, audio or video upload controls. |

### E. General Mivesu invitation

| Feature | Priority | Description | Done when |
|---|---|---|---|
| Invite someone to discover Mivesu | Should have | Let a signed-in user copy or use a general invitation link to the public Mivesu landing page. | The invitation opens only the public landing page. It contains no private letter, jar, card or image data and does not grant access to the sender's account. |
| Invitation measurement | Should have | Measure the use of the general invitation action without tracking private content. | The product records the invitation action (for example, link copied) without recording or exposing the user's personal writing. |

### F. Shared platform, privacy and account controls

| Feature | Priority | Description | Done when |
|---|---|---|---|
| Private-by-default content | Must have | Keep letters, gratitude cards, uploaded pictures, previews and archived content private. | An unauthorised account cannot retrieve or view another user's content or image assets, including through a copied URL. |
| Content ownership | Must have | Restrict viewing and editing to the content owner. | Users can view, change or delete only content they own; changing an identifier or URL does not bypass ownership checks. |
| Private image access | Must have | Ensure uploaded images are not publicly accessible by default. | An image cannot be retrieved by an unauthenticated or unauthorised person; access is checked against the owner's account. |
| Notification centre | Should have | Provide an in-app location for relevant notifications. | The owner can view the three-day reminder and opening notification in the application. |
| Notification privacy | Must have | Prevent private content from appearing in email or in-app notification previews. | Notification messages may say that a letter is ready but never include letter text or pictures; opening the letter requires authenticated access. |
| Email delivery | Must have | Attempt email delivery for verification, password recovery, the three-day reminder and opening notification. | Each defined event triggers the appropriate email attempt; delivery failure is handled without blocking account access or letter availability. |
| Account deactivation | Must have | Immediately deactivate an account when the user confirms account deletion, starting a 30-day grace period. | The account is deactivated immediately; the user cannot use it during the grace period unless they follow the account recovery/cancellation process. |
| Permanent account deletion | Must have | Permanently delete the account and associated personal content after the 30-day grace period. | The account and associated letters, cards and images are deleted from active systems after 30 days. The user-facing explanation accurately describes any backup or provider retention that continues beyond that point. |
| Destructive-action confirmation | Must have | Protect users from accidental deletion or other destructive account actions. | The user is told what will happen and must confirm; sensitive actions require verified account control. |

### G. Future capabilities — not MVP commitments

| Capability | Priority | Future purpose | Future Done-when (not an MVP acceptance criterion) |
|---|---|---|---|
| Birthday experiences | Later | Create personalised birthday experiences. | A user can create, personalise, save and revisit a birthday experience after its scope is separately approved. |
| Milestone experiences | Later | Preserve important personal milestones. | A user can create and revisit a milestone experience using an approved milestone flow. |
| Personal growth experiences | Later | Support longer-term personal reflection. | A user can create and revisit a personal-growth experience with separately approved prompts and content rules. |
| Memory collections | Later | Organise meaningful memories. | A user can create a collection, add eligible content and reopen the collection. |
| Yearly recap | Later | Provide a reflective recap of a user's experiences. | A user can view a recap generated from the data and rules explicitly approved for that feature. |
| AI-assisted writing | Later | Explore optional assistance without replacing the user's personal voice. | If approved, a user can choose whether to use assistance, review suggestions and retain control over all final writing. |
| Audio and video | Later | Support richer personal content. | If approved, users can add, play and remove supported media within defined privacy and file limits. |
| Collaborative experiences | Later | Allow more than one person to contribute. | If approved, invited participants can contribute only within the creator's defined permissions. |
| Shared personal experiences | Later | Allow a creator to share a personal experience through a controlled, revocable method after a separate privacy design. | If approved, only intended recipients can access the shared experience, and the creator can revoke access. |
| Premium capabilities | Later | Explore paid capabilities such as additional uploads or advanced features. | If approved, users can understand plan limits and successfully access the capabilities included in their active plan. |
| Native applications | Later | Consider Android and iOS applications after the web product is established. | If approved, a supported native application provides the agreed core experience on its target platform. |
| Experience creation for others | Later | Allow users to create experiences for friends and family. | If approved, a creator can create and deliver an experience for an intended recipient under defined privacy rules. |

## 3.4 Screen and state inventory

The MVP should include the following screens or user-visible states. A state does not necessarily require a separate page or route.

| Screen/state | What the user does or sees |
|---|---|
| Landing page | Understands Mivesu and chooses to register or sign in; also receives general product invitations. |
| Registration | Enters account details. |
| Email verification | Confirms the email address and receives a clear expired/invalid-link recovery path. |
| Sign-in | Accesses an existing account. |
| Password recovery | Requests a password reset. |
| Password reset | Sets a new password. |
| Expired/used reset link state | Understands that the link cannot be used and can request another. |
| Dashboard | Views the two available experiences and saved content. |
| Empty dashboard/content state | Sees a clear invitation to create the first letter or jar/card. |
| Letter editor | Writes and edits a letter. |
| Letter picture management | Uploads, removes and arranges up to five pictures using approved controls. |
| Upload progress/failure state | Sees progress, identifies failed pictures and retries individually. |
| Letter customisation | Chooses a curated theme, font, colour and background. |
| Letter preview | Reviews the current letter presentation. |
| Opening-date selection | Chooses immediate availability or a future date. |
| Scheduled/locked letter state | Sees the opening date and cannot open the letter early. |
| Saving/offline state | Sees whether changes are saving, server-saved or waiting to sync. |
| Draft recovery/conflict state | Receives a clear recovery action if changes cannot be synchronised automatically. |
| Letter saved state | Receives confirmation after server-confirmed saving. |
| Letter detail/opening | Views an eligible saved or opened letter. |
| Saved letters/history | Finds existing letters. |
| Archive | Finds archived letters. |
| Delete confirmation | Reviews the consequence before deleting content. |
| Gratitude Jar creation | Creates and names a jar. |
| Gratitude Jar view | Sees the jar and saved cards. |
| Gratitude card editor | Writes and saves a gratitude note. Cards are text-only in the MVP; picture, audio and video attachments are excluded. |
| Gratitude card detail | Opens a previously saved card. |
| Notification centre | Views relevant in-app notifications without exposing private content in previews. |
| General invitation action | Copies or shares a link to the public Mivesu landing page without sharing personal content. |
| Account/profile settings | Manages email, password and notification preferences. |
| Privacy/deletion settings | Reviews privacy controls and initiates deactivation/deletion. |
| Deletion confirmation/status | Understands the request, 30-day grace period and deletion status. |

**Navigation requirement:** Users can return to the dashboard from primary experience screens without losing confirmed saved work. Unsynchronised work must show its status and recovery options.

## 3.5 AI behaviour

There is no AI integration in the MVP.

Writing assistance is provided through predefined prompts only. The application must not automatically generate, rewrite or replace a user's personal letter or gratitude note.

AI may be considered for future capabilities only after a separate use case, trust review and behaviour rules are approved.

---

# Layer Four: Quality and technology

## 4.1 Launch platform

**Platform:** Responsive web application.

Mivesu launches as a web application accessible through mobile, desktop and tablet browsers. Native Android and iOS applications are outside the MVP.

The interface must adapt to supported screen sizes without removing essential functionality.

## 4.2 Performance requirements

The following are product quality targets. They are not measured results or guarantees until validated through testing.

| Requirement | Proposed target | Validation needed |
|---|---|---|
| Initial main-screen loading | Main dashboard content should become usable within 3 seconds on the agreed representative mobile device and network profile. | Record device, browser, network profile and measurement method; test before release. |
| Main-screen loading on a constrained connection | Show useful loading feedback and prioritise text and essential controls; do not block the user indefinitely. | Test on the agreed constrained mobile network profile and document the result. |
| Common interactions | Visible response within approximately 200 ms for ordinary client-side interactions where practical. | Identify interactions and measurement method. |
| Save feedback | Show Saving, Saved only after server confirmation, or Waiting to sync. | Test successful save, slow save, failed save and offline save. |
| Image upload | Show progress and a clear failure state. | Test successful upload, rejected file, interrupted upload and retry. |
| Long operations | Provide visible feedback rather than appearing frozen. | Test representative long-running actions. |

These targets must be validated using representative devices and connections before release sign-off. Do not claim a target has been met without test evidence.

## 4.3 Security requirements

1. Authentication must use an established, secure authentication mechanism.
2. Passwords must never be stored as readable text.
3. Password reset actions must use time-limited verification; successful reset links cannot be reused.
4. Personal content must be protected by authenticated ownership checks.
5. Private images, previews and archived content must not be publicly accessible by default.
6. Changing a content identifier or URL must not allow a user to access another person's content.
7. Secrets and credentials must not be placed in client-side code or public repositories.
8. Production traffic must use HTTPS.
9. Destructive account actions must require clear confirmation and verified account control.
10. Uploaded image type and size must be validated on the server, not only by trusting the file name or browser-provided type.
11. Unsupported or invalid files must be rejected safely.
12. Access to uploaded image files must be restricted to the authenticated owner.

Accepted formats are JPEG, PNG and WebP, with a maximum size of 10 MB per picture. The server must validate the actual file content and size; browser-provided file names and MIME types are not sufficient.

## 4.4 Privacy requirements

- Letters, gratitude cards, uploaded pictures, previews and archived content are private by default.
- Only the authenticated owner can access private personal content.
- Personal content must not be shared publicly by default.
- Email and in-app notification previews must not contain letter text or pictures.
- A notification may state that a letter is ready, but the user must authenticate to open it.
- The MVP contains no AI feature and must not automatically generate or rewrite personal content.
- Users must be able to archive or delete eligible content.
- Users must be able to initiate account deactivation and deletion.
- The deletion policy uses a 30-day grace period after the user confirms account deletion. The account is deactivated immediately. The user may cancel deletion during the grace period through the account recovery process, after verifying account ownership. After 30 days, personal content and images are permanently deleted from active systems. Backup and service-provider retention must be described accurately and must follow the actual provider retention schedules; the product must not promise immediate removal from backups if that is not technically true. This policy must be checked against applicable legal requirements and provider capabilities before launch.
- Privacy explanations must use understandable language.

## 4.5 Saving, network interruption and recovery

Mivesu must tolerate temporary connection interruptions while users create personal content.

Required behaviour:

1. Preserve the latest locally available draft changes where technically possible.
2. Show one of these understandable states: **Saving**, **Saved**, or **Offline — changes waiting to sync**.
3. Show **Saved** only after the server confirms the save.
4. Retry synchronisation when connectivity returns.
5. Do not silently replace newer content with older content.
6. If a conflict cannot be resolved automatically, explain the situation and provide a recovery action.
7. Do not discard successfully saved content when a later save fails.
8. Protect locally stored draft content when a user signs out or another account uses the same browser. The implementation must not expose one user's draft to another account.
9. Tell the user when changes remain unsynchronised before they leave or close the editor, where the browser permits that warning.

**Acceptance test:** Enter or change letter content, wait for server-confirmed save, reload or sign in on another device, and confirm the content is present. Repeat with the network interrupted before server confirmation and verify that the interface does not falsely report a completed save.

## 4.6 Picture upload and presentation

- Each letter supports up to five pictures.
- The interface explains the five-picture limit.
- The server validates permitted image formats and maximum file size.
- Unsupported or invalid files are rejected with a clear explanation.
- Upload progress is visible.
- Failed uploads can be retried individually.
- Successfully uploaded pictures remain available if another picture fails.
- Images are optimised appropriately to manage loading time and storage costs.
- Images are private and accessible only to their owner.
- Accepted formats are JPEG, PNG and WebP, with a maximum size of 10 MB per picture.
- The MVP supports adding, removing, reordering and positioning pictures within a small set of predefined layouts. Advanced free-form editing is excluded.

## 4.7 Scheduled opening and notifications

- The creator chooses immediate availability or a future opening date.
- The interface displays the selected date clearly.
- The product remains date-based; a separate time picker is not part of the confirmed requirement.
- The letter becomes available at 00:00 at the start of the selected opening date in the timezone saved when the user schedules it. The saved timezone remains attached to that letter's schedule.
- A reminder is sent three calendar days before the scheduled opening date, using the saved timezone. If the letter is created or rescheduled too late for that reminder, the reminder is skipped and the opening notification is still sent.
- The letter becomes available according to its schedule even if email delivery fails.
- An in-app notification provides another way to discover that the letter is available.
- Email delivery is attempted for the reminder and opening notification.
- Failed email delivery is retried using a bounded retry policy with duplicate-event protection. The exact retry intervals are an implementation configuration, not a user-facing product decision.
- Duplicate notifications for the same scheduled event should not be generated under normal retry conditions.
- Notification content must not include the letter's text or pictures.

## 4.8 Accessibility

The initial release should support:

- Readable text sizes.
- Sufficient colour contrast.
- Clear form labels.
- Keyboard navigation.
- Visible keyboard focus.
- Meaningful alternative text for relevant images.
- Screen-reader-friendly interface structure.
- Scalable text and responsive layouts.
- Reduced-motion preferences where animations are used.
- Clear error messages with recovery instructions.

**Accessibility target:** WCAG 2.2 AA. Before release, complete automated checks and manual keyboard, focus, contrast, form-label and screen-reader checks on the primary journeys. Record known exceptions and do not claim conformance without evidence.

## 4.9 Cost and resource requirements

The approved budget for this class-project development phase is zero. Use free tools and free service tiers only. No paid subscriptions, paid add-ons, paid domains or usage charges are authorised.

The product should:

- Avoid unnecessary infrastructure complexity.
- Limit each letter to five pictures in the MVP.
- Avoid imposing a fixed product count on gratitude cards; reasonable service/storage limits may apply.
- Enforce the approved image limits: JPEG, PNG and WebP, up to 10 MB per picture.
- Monitor hosting, storage, email and other recurring service costs.
- Do not introduce paid infrastructure or incur any charge; stop and ask if a free-tier limit blocks the work.
- Make usage and costs reviewable as adoption grows.

No paid infrastructure or service usage is authorised for this class-project phase.

## 4.10 Selected technology direction and class-project setup

The founder has selected the following implementation direction. These are approved project constraints for the class-project phase: use free tools and free service tiers only, and do not introduce paid services or charges. The coding agent's operational cost and approval rules are defined in the root `agent.md`.

| Area | Approved choice | Project rule |
|---|---|---|
| Application framework | Next.js 16 using the App Router | Use the App Router; do not introduce another framework. |
| UI library | React 19 | Use the React version compatible with the selected Next.js release. |
| Language | TypeScript with strict mode | Keep strict type checking enabled. |
| Styling | Tailwind CSS 4 | Use for responsive styling and reusable visual patterns. |
| Runtime | Node.js 24 LTS | Use the latest available Node.js 24 LTS patch at project setup and record the exact installed version in the project. |
| Package manager | npm | Use npm and commit `package-lock.json`; do not switch package managers. |
| Database | One Supabase-managed PostgreSQL Free project | Use the same hosted project for class development and demonstration; do not create a paid or separate production environment for this class exercise. |
| Authentication | Supabase Auth | Use for registration, verification, sign-in and password recovery. |
| File storage | Supabase Storage on the Free plan | Store letter pictures privately; do not use public buckets for personal content. |
| Data access | Supabase JavaScript client with PostgreSQL RLS | Do not add Prisma or another ORM for the MVP. |
| Local application runtime | Next.js development server on the founder's computer | The application runs locally and connects to the hosted Supabase Free project. |
| Local database stack | Not required | Do not require Docker or a local Supabase stack for the approved class-project workflow. |
| Scheduled work | Supabase Cron invoking Supabase Edge Functions | Use only capabilities available within the free plan's limits. |
| Transactional email | Resend Free, where account/domain configuration permits | Do not purchase a domain or upgrade to a paid email plan. Keep development/testing possible without paid email delivery. |
| Hosting/deployment | Vercel Hobby, optional | Local development is the default; deploy only within the free Hobby limits. |
| Unit testing | Vitest | Use for application logic and utilities. |
| Browser/end-to-end testing | Playwright | Use for the main user journeys and important failure states. |
| Linting | ESLint | Run on relevant changes and before completion. |
| Version control | Git and GitHub Free | Keep the class project in a Git repository; no paid Git service is required. |

### 4.10.1 Version and dependency rules

- Use Node.js 24 LTS and npm.
- At initial project setup, install mutually compatible stable releases of the selected framework and tools, then record the exact resolved versions in `package.json` and `package-lock.json`.
- The lockfile is the source of truth for installed dependency versions. Do not use floating dependency versions or casually upgrade packages.
- Do not add an ORM, paid SDK, new backend service or major dependency without founder approval.
- Do not invent terminal commands. The agent must inspect `package.json` and the installed tool configuration before running project scripts.
- Keep the setup reproducible using the committed lockfile.

### 4.10.2 Development services and cost boundary

- Use one Supabase Free project for the class project's development and demonstration.
- Run the Next.js application locally and connect it to that Supabase project using environment variables.
- Docker and local Supabase are not required for this approved workflow.
- Use Supabase Free, Resend Free and Vercel Hobby only where their current free-plan limits support the task.
- Do not enter payment details, start a trial that converts to paid, enable paid usage or incur charges for this project.
- If a free-plan limit prevents a feature or test from working, stop and report the limitation. Do not upgrade or substitute a paid service.
- Free services may pause, impose quotas or change their terms. The project must remain demonstrable locally where practical, and the founder must be told when a provider limitation affects a test or feature.
- Resend may be used for actual email delivery only when the free account and sender/domain configuration allow it. Do not buy a domain for this class project. If external delivery is unavailable, document and use a safe development/testing method without claiming that a real email was delivered.

### 4.10.3 Database and migration constraints

- Supabase-managed PostgreSQL is the only database for the MVP.
- Supabase JavaScript client and PostgreSQL RLS are approved; no separate ORM is approved.
- Migration files may be prepared for review, but a migration must not be applied to the shared Supabase project without the founder's explicit approval after reviewing its contents and effects.
- Destructive SQL, dropping or truncating tables, resetting the project, or deleting stored user content require explicit founder approval.
- Non-destructive migration changes must be tested against available development data, with relevant RLS and ownership behaviour verified.
- The Supabase service-role key must never be exposed in client-side code. Browser code uses only the public/anon key with correctly configured RLS; privileged operations remain server-side.

The coding-agent procedure for preparing, presenting, testing and applying migrations is defined in the root `agent.md`.

### 4.10.4 Approved project structure

Use this simple Next.js App Router structure. Add subfolders only when a real implementation need exists.

```text
mivesu/
├── app/                  # Routes, layouts and route handlers
├── components/           # Reusable interface components
├── hooks/                # Custom React hooks
├── lib/                  # Shared utilities and service integrations
├── types/                # Shared TypeScript types
├── public/               # Public static assets only
├── tests/                # Unit and end-to-end tests
├── supabase/
│   └── migrations/       # Reviewed SQL migration files
├── docs/
│   └── audit/            # Assignment and project audit documents
├── .agents/
│   └── skills/           # Task-specific agent skills
├── agent.md              # Coding-agent behaviour and workflow
├── .env.example          # Variable names and safe placeholders only
├── .gitignore
├── package.json
├── package-lock.json
└── tsconfig.json
```

Private user pictures and content must never be stored in `public/`.

### 4.10.5 Project commands and quality checks

The project must expose and maintain these npm scripts:

| Purpose | Approved command |
|---|---|
| Install locked dependencies | `npm ci` |
| Start local development | `npm run dev` |
| Create production build | `npm run build` |
| Start production server | `npm run start` |
| Run lint checks | `npm run lint` |
| Run TypeScript checks | `npx tsc --noEmit` |
| Run unit tests | `npm run test` |
| Run unit tests with coverage | `npm run test:coverage` |
| Run end-to-end tests | `npm run test:e2e` |

These scripts must be configured in `package.json`. The agent must not report a command as passed unless it actually ran successfully. If a script or required browser/runtime is not configured, the agent must report that fact rather than inventing a result.

### 4.10.6 Testing policy

- Use Vitest for unit tests and Playwright for end-to-end tests.
- Aim for at least 80% statement coverage for critical business logic, including scheduling/date calculations, ownership/access helpers, validation, save/recovery logic and notification idempotency.
- The 80% target applies to critical business logic, not every visual component. UI components still require appropriate interaction and accessibility checks.
- End-to-end tests must cover the main authentication, letter creation, picture upload, scheduled opening, Gratitude Jar and private-content access journeys.
- Include important non-happy paths such as network interruption, upload failure, duplicate notification attempts, early access to a scheduled letter and unauthorised access.
- Before reporting a task complete, run the relevant tests, lint and TypeScript checks. Run the production build for changes that can affect application compilation or production behaviour.
- Never hide, skip or weaken a failing test simply to report success. Explain checks that cannot run.

### 4.10.7 Project governance constraints

The founder retains control over changes that can affect project scope, data, security, cost or repository history:

- Work must remain within the approved task and MVP scope.
- Deleting or renaming files, changing authentication or security behaviour, changing database structure, adding a major dependency, or expanding task scope requires founder approval.
- Applying a migration to the shared Supabase project and performing destructive database or stored-content actions require explicit founder approval.
- Commits and pushes to GitHub require approval for the specific action.
- Secrets, credentials, access tokens, private keys and service-role keys must never be committed. `.env.example` contains variable names and safe, non-secret placeholders only.

The root `agent.md` defines the coding agent's required approval and handling procedure.

### 4.10.8 Design direction

The founder will provide the visual design direction separately before detailed interface implementation. The PRD's product character (warm, inviting, nostalgic, playful and expressive) is guidance about the intended experience, not a complete visual system.

Do not invent or lock a brand palette, typography system, illustration style, component aesthetic or final visual direction. Before building detailed UI, read the founder-provided design reference or brief and ask for it if it has not been supplied. Functional structure and accessible interaction requirements may be prepared without deciding the final visual style.

### 4.10.9 Free-tier and provider verification

Provider quotas, plan terms, supported features and retention behaviour can change. Check the actual selected account and provider settings during setup; do not assume a feature is available merely because it appears in this PRD. Do not incur a charge to work around a limitation. Record any unavailable free-tier capability as a blocker for founder review.

## 4.11 Context files

The coding agent should use the following project files as context:

- `docs/idea.md` — the founder's original five-line product idea.
- `docs/audit/prd-questions.md` — discovery questions and recorded founder answers.
- `docs/audit/prd-debate.md` — the PRD audit and proposed fixes.
- `docs/audit/fix-log.md` — the founder's own accepted/rejected fixes and replaced assumption.
- `docs/mivesu-prd-v0.3.md` — this revised product requirements document.

`agent.md` defines coding-agent behaviour and points to this PRD. It must not duplicate product requirements; it contains only the operational instructions needed to follow them. No code or database design is specified in this PRD.

---

# Layer Five: Risks and uncertainty

## 5.1 Risks

| Risk | Potential impact | Mitigation |
|---|---|---|
| Scope expansion | Development becomes too large and the MVP is delayed. | Keep the first release limited to Letter to Yourself and Gratitude Jar. |
| Complex letter editor | Visual editing takes longer than expected. | Define a bounded set of layouts and basic interactions before implementation. |
| Picture storage costs | Storage and delivery costs increase as usage grows. | Keep the five-picture letter limit, define file-size limits and monitor costs. |
| Lost writing | Users lose personal content during interruptions. | Use clear save states, recovery and conflict handling; test network interruption. |
| Email delivery failure | Users miss reminders or opening notifications. | Keep letter availability independent of email; use in-app notifications and a defined retry policy. |
| Incorrect opening dates | Users cannot access letters when expected. | Confirm timezone/date-boundary behaviour and test date transitions. |
| Unauthorised access | Private personal content or pictures are exposed. | Enforce authentication, ownership checks and private file access. |
| Accidental deletion | Users lose meaningful content. | Require confirmation and explain consequences; apply the approved deletion policy. |
| Abandoned letters | Users start but do not complete letters. | Preserve drafts and allow users to return to eligible work. |
| Unclear operating costs | Service expenses exceed what the founder can support. | Track infrastructure, storage and email usage before scaling. |
| Unvalidated user assumptions | The product is designed around imagined rather than observed needs. | Treat personas as hypotheses and validate them through research. |

## 5.2 Remaining blockers and decision dependencies

### During technical setup
1. Record the exact dependency versions resolved during installation in `package.json` and `package-lock.json`.
2. Confirm the free-tier features and quotas available in the founder's actual Supabase, Resend and Vercel accounts. Do not pay to unlock a feature.
3. Configure environment variables using local environment files and keep all secrets out of Git.
4. Configure the approved npm scripts and verify that each command runs.

### Before public release (not a blocker to local class development)
1. Verify the 30-day deletion grace period and backup/provider-retention wording against applicable legal requirements and actual provider capabilities. Do not promise immediate backup deletion unless the providers support it.
2. Verify production email sender/domain configuration using an already available domain; do not purchase one for this class project.
3. Run privacy and ownership tests against every private content type and uploaded image.
4. Test autosave and network recovery, including signing out and using a shared browser.
5. Test upload validation, interruption and individual retry.
6. Test date and timezone boundaries, reminders, duplicate event handling and email failure.
7. Validate performance using documented representative devices, browsers and network conditions.
8. Validate accessibility against the WCAG 2.2 AA target using automated and manual checks.
9. Confirm that the selected free service tiers still support the required release workload. If they do not, report the limitation and do not incur a charge.

## 5.3 Edge cases

### Edge case 1 — User loses internet while writing

**Scenario:** A user is writing a letter and the connection stops before the server confirms the latest save.

**Expected behaviour:**

- The application preserves the latest locally available changes where technically possible.
- The user sees **Offline — changes waiting to sync** or an equivalent clear status.
- The application does not falsely report a server save.
- When connectivity returns, the application attempts to synchronise.
- If a conflict occurs, the user receives a clear recovery action rather than silent replacement.
- Local draft data is not exposed to another account using the same browser.

### Edge case 2 — One picture fails to upload

**Scenario:** A user selects several pictures, but one upload fails.

**Expected behaviour:**

- Successfully uploaded pictures remain available.
- The failed picture is identified.
- The user can retry the failed picture without uploading all successful pictures again.
- Unsupported type or size is explained clearly.
- Uploaded pictures remain private to their owner.

### Edge case 3 — Opening date arrives but email delivery fails

**Scenario:** A letter reaches its scheduled opening date, but the email provider cannot deliver the notification.

**Expected behaviour:**

- The letter becomes available according to the approved date/timezone rule.
- The user's account shows that the letter is available.
- An in-app notification is provided.
- Email delivery may be retried according to the approved policy.
- Email delivery does not control whether the user can open the letter.
- Notification content does not reveal the letter itself.

### Edge case 4 — User tries to open a scheduled letter early

**Scenario:** The creator visits a future letter before its opening date.

**Expected behaviour:**

- The letter remains unavailable for opening.
- The interface clearly displays its scheduled opening date.
- The creator can edit eligible written content before the date.
- The interface does not suggest that the letter is missing or lost.

### Edge case 5 — User accidentally deletes a letter

**Scenario:** A user chooses to delete a personal letter.

**Expected behaviour:**

- The application asks for confirmation.
- The consequences are explained in plain language.
- The application does not perform the deletion before confirmation.
- The result follows the approved content-deletion and retention policy.

### Edge case 6 — Duplicate notification delivery

**Scenario:** A scheduled notification is triggered more than once because of a retry or repeated event.

**Expected behaviour:**

- The same scheduled event does not create duplicate in-app notifications under normal retry conditions.
- Repeated emails are avoided under normal retry conditions.
- Letter availability remains correct regardless of notification delivery.

### Edge case 7 — User requests account deletion

**Scenario:** A user requests account deletion.

**Expected behaviour:**

- The user receives a clear explanation of deactivation, waiting period and permanent deletion.
- The user confirms the destructive action through a verified account-control step.
- The account enters the approved deactivation state.
- Associated letters, gratitude cards, pictures and pending notifications are handled according to the approved policy.
- Permanent deletion follows the approved retention period.
- The 30-day grace period is the product decision. The exact backup and provider retention wording must be verified against the selected providers and applicable legal requirements before launch.

### Edge case 8 — User changes device

**Scenario:** A user starts a letter on a smartphone and later signs in on a laptop.

**Expected behaviour:**

- Server-confirmed account content is available on the new device.
- The interface remains responsive.
- The user can continue an eligible saved letter without starting again.
- Unsynchronised local-only changes are not represented as available on the new device until synchronisation is confirmed.

### Edge case 9 — User receives a notification on a shared device

**Scenario:** A user receives an email or device notification while someone else can see the screen.

**Expected behaviour:**

- The notification does not show the letter's text or pictures.
- It only indicates that a letter is ready or that a relevant Mivesu event occurred.
- Opening the content requires the user's authenticated account.

### Edge case 10 — User tries to access another user's picture

**Scenario:** A user copies or changes an image URL belonging to another account.

**Expected behaviour:**

- The image is not returned to the unauthorised user.
- Access is checked against the authenticated owner.
- The application does not expose private image content through a public link.

## 5.4 Assumptions and proposals

| ID | Assumption or proposal | Status |
|---|---|---|
| A1 | Mivesu initially supports English only. | Confirmed direction |
| A2 | Mivesu launches as a responsive web application. | Confirmed direction |
| A3 | The MVP contains Letter to Yourself and Gratitude Jar only. | Confirmed decision |
| A4 | Gratitude Jar cards are text-only in the MVP. | Founder-approved MVP decision |
| A5 | Gratitude Jar cards do not support picture, audio or video uploads in the MVP. | Founder-approved MVP decision |
| A6 | Each Letter to Yourself supports up to five pictures. | Confirmed direction |
| A7 | Gratitude notes/cards have no fixed product-imposed count, subject to reasonable service/storage limits. | Confirmed direction |
| A8 | The first-letter completion target is 60%, measured among eligible verified accounts using the defined completion event. | Founder-approved target; validate after launch |
| A9 | The six-month user ambition is 5,001–10,000 registered users. | Founder-selected ambition |
| A10 | Mivesu uses the selected Next.js, TypeScript, Tailwind, Supabase, Resend and Vercel direction described in Layer Four, using free tiers only for this class-project phase. | Founder-approved technical direction; exact resolved package versions are recorded in the project lockfile. |
| A11 | The performance targets in Layer Four must be validated on documented representative devices, browsers and network conditions. | Quality requirement; evidence required before release |
| A12 | A scheduled letter opens at 00:00 on its selected date in the timezone saved when it is scheduled. | Founder-approved product rule |
| A13 | Account deactivation is immediate, followed by a 30-day grace period before deletion from active systems. | Founder-approved product rule; legal/provider retention wording must be verified before launch |
| A14 | The first release will not contain shared personal-experience links. | Confirmed MVP scope decision |
| A15 | A general Mivesu discovery invitation links only to the public landing page and never shares private content. | Founder-approved MVP feature |
| A16 | Letter pictures can be added, removed, reordered and positioned within a small set of predefined layouts. | Founder-approved MVP rule |
| A17 | Only one unfinished letter draft may be active at a time; saved, scheduled and opened letters remain available. | Founder-approved MVP rule |
| A18 | Future Mivesu categories may be developed after the two MVP experiences are validated. | Future direction, not a commitment |
| A19 | Letter pictures accept JPEG, PNG and WebP, up to 10 MB each. | Founder-approved MVP limit |
| A20 | Each user has one personal Gratitude Jar in the MVP. | Founder-approved MVP rule |
| A21 | The three-day reminder is sent three calendar days before opening; if scheduling happens too late, it is skipped. | Founder-approved MVP rule |
| A22 | The opening notification is sent in-app and by email; email failure does not prevent access. | Founder-approved MVP rule |
| A23 | Account deletion has a 30-day grace period before deletion from active systems. | Founder-approved product rule; legal/provider verification remains required |
| A24 | The MVP includes a general invitation to the public Mivesu landing page only. | Founder-approved MVP rule |

## 5.5 Remaining open questions

There are no remaining founder decisions about the MVP's product scope or class-project technical direction that the coding agent needs to ask before beginning approved implementation tasks.

The following are verification activities, not unresolved founder choices:

- Confirm actual free-tier quotas and enabled features in the founder's provider accounts. Do not pay to unlock a feature.
- Verify provider backup-retention behaviour and applicable legal requirements before publicly launching account deletion.
- Verify whether the existing Resend account/sender configuration supports free email delivery. If not, use a safe development/testing method and report that live delivery is not configured.
- Record representative devices and network conditions when collecting performance and accessibility evidence.
- Future experience categories, paid plans and AI capabilities remain future product exploration, not MVP requirements.

**Founder-supplied design input:** The visual design direction (brand palette, typography, illustration style, component aesthetic and detailed UI references) has not yet been supplied. This is the only intentionally outstanding founder creative input for detailed interface design. The coding agent must not invent it; request the design brief/reference before implementing the final visual system.

## 5.6 Milestones

These are proposed delivery stages, not fixed calendar commitments.

| Milestone | Work | Expected outcome |
|---|---|---|
| 1. Product and design definition | Apply the approved product requirements, confirm user flows and screen states, and receive the founder's visual design direction. | Approved product and design scope. |
| 2. Technical foundation | Set up the approved free-tier stack, pin compatible dependencies, configure authentication and establish the core application structure. | Users can register, sign in and access the dashboard. |
| 3. Letter to Yourself | Build writing, approved picture upload/arrangement, customisation, saving and opening-date behaviour. | A user can complete a letter end to end. |
| 4. Gratitude Jar | Build the approved single personal jar with text-only card creation, storage and revisiting. | A user can create and revisit gratitude cards. |
| 5. Notifications and privacy | Complete reminders, opening notifications, ownership controls, account settings and deletion behaviour. | Personal content and scheduled experiences behave as specified. |
| 6. Testing and reliability | Test responsive behaviour, network interruptions, uploads, dates, privacy, deletion and recovery. | Critical MVP journeys pass agreed tests. |
| 7. Launch preparation | Review performance, costs, errors, accessibility and user-facing explanations. | Mivesu is ready for its first release. |

---

# Updated PRD reliability check

| No. | Reliability requirement | Status | Notes |
|---|---|---|---|
| 1 | Every feature has a plain description. | Pass | MVP features have plain descriptions and concrete behaviours. |
| 2 | Every feature has a priority: Must have, Should have or Later. | Pass | MVP and future capability tables assign priorities. |
| 3 | Every feature has a testable Done-when condition. | Pass | MVP features have observable Done-when conditions; future capabilities are separately marked as non-MVP. |
| 4 | There are no unexplained vague terms. | Pass with validation notes | Picture layout, storage boundaries and performance validation are defined; provider quotas and test conditions are verified against actual accounts and devices. |
| 5 | All five framework layers are present and in the correct order. | Pass | Layers One through Five are included and ordered correctly. |
| 6 | Assumptions are labelled in Layer Five. | Pass | Assumptions and proposals are listed with status and founder decisions identified. |
| 7 | Remaining uncertainties are documented and separated from founder decisions. | Pass | Provider, legal and release-verification activities are distinguished from the one outstanding founder design input. |
| 8 | The user journey and user flow are clearly distinguished. | Pass | The journey includes emotions/frustrations; flows list steps only. |
| 9 | MVP scope and future vision are clearly separated. | Pass | Two experiences are MVP; excluded/future capabilities are separately listed. |
| 10 | Quality requirements are specific and testable. | Pass with validation dependencies | Security/privacy and recovery acceptance outcomes are defined. Performance and accessibility require documented test evidence before release. |
| 11 | There is no code or database design in the PRD. | Pass | No implementation code or database schema is specified. |
| 12 | No unsupported product decisions are presented as confirmed. | Pass | Approved product and technical decisions are identified; provider/legal verification is explicitly separated from founder decisions. |
| 13 | Product requirements are owned by the PRD; agent workflow is owned by `agent.md`. | Pass | The PRD retains product behaviour and approved project constraints; operational agent instructions are in the root `agent.md`. |
| 14 | Agent-file and PRD references use the canonical filenames. | Pass | The project structure and context references use `agent.md` and `docs/mivesu-prd-v0.3.md`. |

## Final PRD status

**Version 0.3 — Harmonised after the PRD and agent-instructions ownership audit.**

Mivesu remains a responsive web application with two MVP experiences: Letter to Yourself and Gratitude Jar. This version preserves the approved product decisions and acceptance criteria, while clarifying document ownership and references. The product rules include the letter draft limit, picture editor scope, Gratitude Jar media and jar count, invitation scope, scheduled opening timezone, notification behaviour, account deletion grace period and selected technology direction.

The product scope and class-project technical direction are defined. Remaining checks concern provider capabilities, legal/retention accuracy and release evidence; they do not require the founder to make further MVP product or architecture decisions before local development.

**Build status:** The product scope and class-project development approach are defined for local implementation using the approved free-tier stack. Public release still requires verification of provider retention, email configuration, privacy, accessibility and performance. The founder's visual design direction must be supplied before detailed UI implementation.
