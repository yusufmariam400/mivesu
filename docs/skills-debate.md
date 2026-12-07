# Mivesu --- Five-Persona Skills Debate

**Bootcamp step:** 7f --- Skills debate\
**Date:** 2 December 2026\
**Product source:** `docs/mivesu-prd-v0.3.md`\
**Agent instructions:** root `agent.md`

**Skills reviewed** -
`.agents/skills/private-content-security/skill.md` -
`.agents/skills/save-and-recovery/skill.md` -
`.agents/skills/scheduled-letters/skill.md`

## 1. Purpose and review method

This is a structured, simulated debate between five reviewer
perspectives required by the bootcamp: 1. Product Manager 2. Skeptical
Engineer 3. Context Engineer 4. AI Trust/Security Reviewer 5. Real User

These are simulated reviewer perspectives, not interviews with five
actual people or findings from user research. Each reviewer challenges
the skills from a different responsibility. The discussion is grounded
in Mivesu's PRD v0.3, the root `agent.md`, and the three skills being
reviewed.

The reviewers assess whether each skill is justified by the PRD, has
clear load/skip conditions, adds practical implementation guidance
without duplicating the PRD, handles non-happy paths, and has a useful
done checklist.

## 2. Product context

Mivesu's MVP contains exactly two experiences: Letter to Yourself and
Gratitude Jar. Personal content is private by default. Letters support
up to five JPEG, PNG or WebP pictures, each no larger than 10 MB, with
server-side validation. Letter writing must support automatic saving and
draft recovery. A scheduled letter opens at 00:00 on the selected date
in the timezone saved when it was scheduled. A three-calendar-day
reminder is sent when eligible; if scheduling happens too late, it is
skipped. Email failure must not prevent letter availability. Normal
retries must not create duplicate notifications.

The root `agent.md` also establishes the approved Supabase/RLS
direction, private storage, server-side ownership checks, truthful save
states, zero-budget/free-tier constraints, founder approval boundaries
and testing requirements.

------------------------------------------------------------------------

## 3. Debate transcript

### Round 1 --- Private Content and Security

**Product Manager:**\
I think this skill is essential. Mivesu is built around personal letters
and gratitude notes. If users cannot trust that their content is
private, the product loses its purpose. The skill correctly covers
authentication, ownership, private storage, picture uploads and account
deletion.

**Skeptical Engineer:**\
I agree with the need, but I want to challenge one thing. Saying that a
picture is private is not enough. What happens if a user copies an image
URL and another person opens it? What happens if someone changes the ID
in a request to access another user's letter?

**AI Trust and Security Reviewer:**\
Exactly. The skill needs to make it clear that access must be checked
when the data or image is retrieved. It cannot rely on hiding a button
or checking ownership only in the interface. The server must enforce
ownership.

**Real User:**\
And I don't want my private letter appearing just because somebody has a
link to a picture. I also don't want the contents of my letter appearing
in an email notification that someone else might see.

**Context Engineer:**\
Those are valid points, but let's check whether we're creating
unnecessary instructions. The PRD already establishes privacy by
default, private storage and ownership. The skill should explain how the
agent applies those requirements, not copy the entire PRD.

**Skeptical Engineer:**\
Then let's make the test explicit: try accessing another user's picture
using a copied URL or modified record ID. If access succeeds, the task
is not done.

**AI Trust and Security Reviewer:**\
Agreed. And for account deletion, the skill must not promise that
backups are immediately deleted. The PRD says provider retention and
legal requirements still need verification.

**Product Manager:**\
Good. That keeps the skill focused and protects the product promise.

**Decision:** Keep the security skill. Its ownership checks, private
image access, server-side validation and deletion cautions are
appropriate. No additional security skill is needed.

### Round 2 --- Saving and Recovery

**Product Manager:**\
This is probably one of the most important skills because people are
putting personal thoughts into Mivesu. Losing a letter could damage
their trust in the product.

**Real User:**\
I want to know whether my writing has actually saved. If I see "Saved",
I should be able to trust that. I don't want to close the page and
discover that the last few paragraphs disappeared.

**Skeptical Engineer:**\
That brings me to the save states. The skill says the agent must
distinguish between `Saving`, `Saved`, and
`Offline — changes waiting to sync`. That's good. But what happens if
the internet goes off before the server confirms the save?

**Context Engineer:**\
The skill already says to preserve locally available changes where
technically possible and not falsely report a server save. That's useful
implementation guidance beyond simply repeating the PRD.

**Skeptical Engineer:**\
But I have another concern. The conflict example suggests preserving
both versions. We shouldn't imply that the implementation can always
merge or preserve both versions. That depends on how the conflict is
handled.

**AI Trust and Security Reviewer:**\
And whatever local recovery mechanism is used, it must be isolated by
account. Imagine someone signs out on a shared computer and another
person signs in. The previous person's unsynchronised letter must not
appear in the new account.

**Real User:**\
Yes. I would be very uncomfortable if someone else could see something I
had written just because we used the same browser.

**Product Manager:**\
There's one more small gap. The skill focuses on letters, but Gratitude
Jar cards also need accurate saving. We don't need another skill for the
jar, but if someone changes how card saving or recovery works, shouldn't
this skill load?

**Context Engineer:**\
I agree, with a boundary. We shouldn't make this a general Gratitude Jar
skill. It should load only when the task affects persistence, retries,
offline handling or recovery.

**Skeptical Engineer:**\
And if two versions conflict and the implementation cannot safely
resolve them, the agent should stop and ask rather than silently
overwrite one.

**Decision:** Keep the saving skill. Add the Gratitude Jar persistence
trigger, and change the conflict example so it does not promise that
both versions can always be merged or preserved.

### Round 3 --- Scheduled Letters

**Product Manager:**\
The scheduled-letter experience is a core part of Mivesu. A user writes
something today and expects to receive it at a meaningful future time.
The date and timezone rules must be dependable.

**Real User:**\
If I schedule a letter while I'm in Nigeria and then travel, I still
expect it to open according to the time I originally selected. I don't
want travelling to change the date unexpectedly.

**Skeptical Engineer:**\
That's why the skill correctly says to save the timezone when the letter
is scheduled. It also specifies midnight at the beginning of the
selected date in that saved timezone.

**Context Engineer:**\
It also has a useful load condition. It should load for scheduling, date
calculations, reminders, notifications and scheduled processing --- not
for every ordinary letter task.

**AI Trust and Security Reviewer:**\
I want to focus on notifications. The notification should tell the user
that the letter is ready, but it must not expose the actual letter text
or pictures. That's especially important for shared devices and
notification previews.

**Skeptical Engineer:**\
Now consider a scheduled job that runs twice. Or an email provider that
fails. What happens?

**Product Manager:**\
The PRD already says normal retries should not create duplicate
notifications. It also says email failure must not prevent the letter
from becoming available.

**Skeptical Engineer:**\
Then the skill should explicitly keep availability processing
independent from notification delivery. A failed email must not hold up
the letter-opening process.

**Real User:**\
Exactly. I shouldn't have to wait for an email before I can access
something that is already due to open.

**AI Trust and Security Reviewer:**\
And if the three-day reminder is no longer possible because the user
scheduled the letter too late, skip that reminder. Don't invent a
different reminder schedule.

**Decision:** Keep the scheduled-letters skill. Clarify that
availability remains independent of notification delivery, including
when jobs are retried.

------------------------------------------------------------------------

## 4. Consolidated findings

  -----------------------------------------------------------------------
  Skill             Main strength     Debate finding    Decision
  ----------------- ----------------- ----------------- -----------------
  Private content   Ownership checks, No material gap   Retain without
  and security      private storage,  identified        substantive
                    server-side                         change
                    validation,                         
                    privacy and                         
                    deletion caution                    

  Saving and        Truthful save     Conflict example  Accept two
  recovery          states, local     could             targeted changes
                    recovery,         overpromise;      
                    retries, conflict Gratitude Jar     
                    handling and      persistence       
                    account isolation trigger could be  
                                      clearer           

  Scheduled letters Saved timezone,   Clarify           Accept one
                    midnight opening, independence of   wording change
                    reminder          availability and  
                    eligibility,      notification      
                    email failure and delivery          
                    duplicate retry                     
                    handling                            
  -----------------------------------------------------------------------

## 5. Accepted recommendations

1.  **Saving and recovery --- remove an unsupported guarantee.** Do not
    imply that both conflicting versions can always be merged or
    preserved. Require a safe recovery choice; if the implementation
    cannot safely resolve the conflict, stop and ask the founder rather
    than silently choosing a data-loss trade-off.
2.  **Saving and recovery --- clarify the trigger.** Load the skill for
    Gratitude Jar card persistence when a task changes save
    confirmation, retries, offline handling or recovery. Do not load it
    for unrelated jar presentation work.
3.  **Scheduled letters --- clarify independent processing.** State that
    availability processing remains independent from
    notification-delivery success, including during retries.

## 6. Rejected or constrained recommendations

-   **Create a separate authentication skill:** Rejected. Authentication
    is already covered by `private-content-security`; a separate file
    would split one security responsibility and duplicate instructions.
-   **Create a separate picture-upload skill:** Rejected. Upload
    validation, private storage and image retrieval belong together
    under `private-content-security`.
-   **Create a separate account-deletion skill:** Rejected. Account
    deletion is a sensitive privacy/security workflow and remains under
    `private-content-security`. Provider/legal retention verification
    remains a release dependency.
-   **Create a Gratitude Jar skill:** Rejected. The MVP jar is a single
    personal jar with text-only cards. Its ordinary presentation and
    card creation do not justify another skill. Only
    persistence/recovery work triggers `save-and-recovery`.
-   **Create separate accessibility or testing skills:** Rejected for
    this lean MVP context. The PRD and root `agent.md` already establish
    the accessibility target, test tools, coverage target and reporting
    rules.
-   **Add a specific conflict-merge algorithm or database schema:**
    Rejected. The PRD does not approve a particular implementation. The
    skill should require safe behaviour and escalation, not invent
    architecture.
-   **Promise that both conflicting drafts can always be merged or
    preserved:** Rejected. That is an implementation guarantee not
    established by the PRD.

## 7. Step 7e --- non-happy-path coverage

The sensitive skills explicitly cover non-happy paths:

-   **Private content and security:** an unauthorised person attempts to
    access another user's content by changing a record ID or using a
    copied image URL. Access must be denied.
-   **Saving and recovery:** the connection drops before the server
    confirms a save, or a newer server version exists when an offline
    draft reconnects. The agent must not falsely report Saved or
    silently overwrite newer content.
-   **Scheduled letters:** a scheduled event is retried or triggered
    more than once, or email delivery fails. Normal retries must not
    create duplicate notifications, and email failure must not prevent
    letter availability.

This covers the bootcamp's non-happy-path requirement within the skills
themselves. No separate Step 7e document or folder is needed.

## 8. Final verdict

**PASS --- targeted updates accepted.**

The three-skill structure is appropriate for Mivesu's approved MVP. Each
skill is justified by product requirements, has a clear load/skip
purpose, adds implementation guidance, and includes a relevant failure
scenario. The review does not justify adding more skills.

The accepted changes are deliberately small: -
`private-content-security`: retain. - `save-and-recovery`: clarify the
Gratitude Jar persistence trigger and remove the implied guarantee that
conflicting versions can always be preserved or merged. -
`scheduled-letters`: clarify that availability processing is independent
of notification-delivery success.

The revised skill files are supplied separately. Copy their updated
contents into the matching files under `.agents/skills/` in the Mivesu
project. Keep this review at `docs/audit/skills-debate.md`.

## 9. Review limitation and source documents

This is a document-based simulated debate. It does not replace real
usability testing, security testing, provider verification, or founder
approval of implementation decisions.

Sources reviewed: 1. `docs/mivesu-prd-v0.3.md` --- feature requirements,
security/privacy, saving, scheduling and edge cases. 2. Root `agent.md`
--- approved stack, Supabase/RLS direction, privacy and save-state
rules, founder approval boundaries, testing and workflow. 3.
`.agents/skills/private-content-security/skill.md`. 4.
`.agents/skills/save-and-recovery/skill.md`. 5.
`.agents/skills/scheduled-letters/skill.md`.
