1.  Quote one line from your PRD that, if deleted, would force the agent
    to guess. What would it guess?

One line I think is really important is:

> A scheduled letter opens at 00:00 on its selected date in the timezone
> saved when it is scheduled.

I think this is important because, without that instruction, the agent
might just assume that the letter should open based on whatever timezone
the user's device is currently using.

For example, if someone schedules a letter while they're in Nigeria and
later travels to another country, the opening time could become
confusing. I wanted the behaviour to be clear from the beginning, so the
agent doesn't have to make that decision on its own.

2.  Quote your user journey and user flow. Explain the difference using
    your app.

The user journey in my PRD is about the experience someone has while
using Mivesu, including how they feel at different stages. For example,
creating and opening a future letter is not just about clicking buttons.
There's an emotional side to it because the person is writing something
to their future self and looking forward to opening it.

The user flow, on the other hand, is more about the actual steps the
person takes to complete that experience.

For example, the flow for creating a letter starts with visiting Mivesu,
creating an account, verifying the account, going to the dashboard,
selecting Letter to Yourself, adding a title, writing the letter,
uploading pictures if they want to, personalising it, previewing it and
then choosing whether to open it immediately or schedule it for later.

So, the way I understand it is that the user journey looks at the
experience from the user's perspective, while the user flow shows the
steps they take to get something done.

3.  Pick one must-have feature. Quote its "Done when" clause. How would
    you check that it is truly done?

I'll use the Letter Editor because it's one of the main experiences in
Mivesu.

The Done when clause says:

> Text can be entered, saved, reopened and edited without unintended
> loss of confirmed saved content.

To check that this is actually working, I would create a letter, type
some content and save it. Then I would leave the editor, come back and
check that everything I saved is still there.

I would also edit the letter and check that the changes are saved
properly. I wouldn't just test when the internet is working perfectly. I
would also test what happens if the connection drops while someone is
writing, because I don't want users to lose something personal they've
spent time creating.

4.  Name two things you deliberately kept out of the PRD. Where do they
    live instead, and why?

One thing I kept out of the PRD was the detailed instructions for how
the coding agent should work. Those instructions belong in `agent.md`. I
wanted the PRD to explain what Mivesu is supposed to do, while
`agent.md` explains the rules and boundaries the agent needs to follow
when working on the project.

Another thing I deliberately left open was the exact visual direction of
the product. I didn't want the agent making up colours, typography or an
illustration style on its own. Those decisions should come from a
separate visual brief that I'll provide.

I made these decisions because I wanted the documents to have clear
responsibilities instead of putting every single instruction into one
file.

5.  Quote the migration and Git rules from `agent.md`. What could go
    wrong for users without each rule?

For migrations, the instruction is:

> For a migration, prepare the file, show it to the founder and explain
> its effects. Apply it to the shared project only after explicit
> approval.

The Git rule is that the agent must get my approval before committing or
pushing changes.

I think both rules are important because I don't want the agent making
major changes without me knowing what it's doing.

For example, a database migration could affect how users' letters,
pictures or other personal content are stored. If the agent applies a
migration without approval, it could damage existing data or affect how
the product works.

The Git rule is also important because I want to review changes before
they become part of the project history or get pushed to GitHub. It
gives me more control over what is being added to the project.

6.  Name one conflict the conflict audit found. Which file owns the
    topic now, and why?

One issue the conflict audit identified was the confusion around the PRD
version. Some instructions were still pointing to the older PRD version,
while the current approved version was `mivesu-prd-v0.3.md`.

We corrected the reference so that `agent.md` points to the current PRD.

The PRD owns the actual product requirements, while `agent.md` tells the
agent which PRD to follow and how to work within the project's rules.

I think this matters because I don't want the agent using outdated
information or getting two different instructions about the same thing.

7.  Pick one skill. Explain its "load when" and "skip when" rules. What
    happens to tokens if the skill is removed?

I'll use the `save-and-recovery` skill.

It should load whenever the agent is working on the letter editor,
autosaving, draft persistence, offline behaviour, syncing changes or
recovering drafts.

It should be skipped when the task has nothing to do with writing,
saving, drafts or recovering content.

The reason for having these rules is that I don't want every skill
loading for every task. If the agent is working on something unrelated,
it doesn't need all those extra instructions.

If the skill is removed, the agent loses that focused set of
instructions and may have to rely on the PRD and `agent.md` alone. It
could also miss some of the specific things we want it to consider when
implementing saving and recovery.

8.  Describe a non-happy path your sensitive skill handles. Walk through
    what the user sees.

One example is when someone is writing a letter and suddenly loses their
internet connection.

I don't want the user to think their letter has been saved when it
hasn't actually reached the server.

The app should show that the user is offline and that their changes are
waiting to sync. When the connection comes back, the app should try to
sync those changes.

If there's a conflict between different versions of the draft, the app
shouldn't silently overwrite one version with another. It should provide
a recovery option instead of just losing the user's work.

This is important to me because letters in Mivesu can contain personal
thoughts and memories. Losing that content would be a really bad
experience.

9.  Why is `agent.md` in the project root and not inside `docs`?

I put `agent.md` in the project root because it's the main instruction
file the coding agent should be able to find when it opens the project.

The `docs` folder is where I keep product documents, research and audit
records. But `agent.md` is different because it contains the general
instructions the agent needs to follow while working on the project.

So, keeping it in the root makes its purpose and location clear.

10. Using the tailor shop analogy, explain the difference between the
    PRD, `agent.md` and `skill.md`.

I understand it this way:

The PRD is like the customer's order. It explains what the customer
wants the tailor to make and what the finished outfit should look like.

`agent.md` is like the tailor shop's general rules. It explains how the
tailor is expected to work, what rules to follow and what they shouldn't
do without permission.

`skill.md` is like a specific sewing recipe. It gives the tailor
detailed instructions for carrying out a particular type of work.

So, the PRD explains what needs to be built, `agent.md` explains how the
agent should work in the project, and `skill.md` gives it more focused
instructions for specific tasks.

11. Name one decision where you chose differently from an AI suggestion.
    Why?

One decision I made was not to create a separate skill for every feature
or technical area in Mivesu.

There were suggestions for separate skills covering things like
authentication, picture uploads, account deletion, accessibility and
testing. But I didn't think all of them needed to become separate
skills.

I decided to keep the list lean and use three main skills: private
content security, save and recovery, and scheduled letters.

For example, authentication, picture uploads and account deletion are
covered under private content security because they all relate to
protecting users and their personal content.

I made this decision because I wanted the skills to be useful and
focused. I didn't want to create too many files just for the sake of
having more skills. I also didn't want the agent loading unnecessary
instructions for simple tasks.

12. Compare your original idea note from Step 1 with your final PRD.
    What are two things that changed, and why?

When I look at my original idea note and compare it with the final PRD,
I can see that the original idea was much broader. I had a general
vision of creating a place where people could preserve meaningful
moments, connect with their future selves and appreciate themselves and
the people around them.

As I worked through the PRD, I had to become more specific about what
the first version of Mivesu would actually offer.

The first thing that changed was the type of content and experiences I
wanted to support. In my original idea, I mentioned photographs, videos,
voice recordings and private messages. But for the MVP, I narrowed this
down. Letter to Yourself supports pictures, while Gratitude Jar is
text-based. I left audio and video out because I didn't want to make the
first version unnecessarily complicated.

The second thing that changed was the direction around sharing. My
original idea mentioned creating and sharing experiences and
appreciating the people around you. But in the final PRD, I made the
first version more focused on private personal experiences. Users'
content is private by default, and there's no private sharing between
users in the MVP. The general Mivesu invitation only directs people to
the public landing page.

I made these changes because I wanted to turn the original idea into
something more focused and realistic to build as a first version.

The overall vision hasn't changed. I've just become more specific about
what Mivesu should do first and what can wait until later.
