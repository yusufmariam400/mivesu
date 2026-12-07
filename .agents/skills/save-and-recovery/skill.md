Metadata
name
save-and-recovery
description
Use when implementing or changing letter editing, automatic saving, draft persistence, offline behaviour, synchronisation, or conflict recovery.
Saving and Recovery
Load when
Load automatically when a task touches:
The Letter to Yourself editor or automatic saving.
Draft persistence, local recovery, or synchronisation with the server.
Offline and reconnect behaviour, save retries, or save-status messages.
Conflicting versions of a draft or navigation away from unfinished work.
Gratitude Jar card persistence when the task changes save confirmation, retries, offline handling, or recovery.
Skip when
Skip for tasks that do not affect writing, saving, drafts, synchronisation, or recovery. Do not load for unrelated visual changes that leave these behaviours untouched.
Instructions
Read the PRD requirements for automatic saving, draft recovery, and network interruption. This skill adds implementation guidance; it does not replace the PRD.
Keep the three user-visible save states accurate: Saving, Saved, and Offline — changes waiting to sync. Show Saved only after server confirmation.
Preserve the latest locally available changes where technically possible when the connection is interrupted. Do not present local-only changes as server-saved or available on another device.
Retry synchronisation when connectivity returns. Make retries safe so that repeating an operation does not accidentally duplicate or damage saved content.
Protect confirmed server content if a later save fails. A failed save must not erase or replace an earlier confirmed version.
Detect when the local draft and server version cannot safely be reconciled. Do not silently overwrite newer content with older content. Present a clear recovery choice and explain what needs attention. Do not promise that both versions can always be merged or preserved if the implementation cannot safely do so.
Keep locally stored draft data isolated by account. Signing out or another person using the same browser must not expose the previous user's draft.
Warn users about unsynchronised changes before they leave or close the editor where the browser permits it.
Test the interrupted-save and conflict paths, not just the successful save path. If the implementation cannot safely recover a situation, explain the limitation and ask before choosing a data-loss trade-off.
Done checklist
Saved is shown only after server confirmation.
Offline changes are clearly identified as waiting to sync.
Reconnection attempts synchronisation without losing confirmed content.
Conflicts do not silently overwrite newer content.
Recovery gives the user a clear next action.
Local drafts are isolated between accounts.
Relevant interruption, retry, reload, and recovery tests pass, or blockers are reported.
Example
A user writes a paragraph while offline, then reconnects after another version of the letter has already been saved. Do not silently replace either version. Present a safe recovery choice; if the available implementation cannot safely resolve the conflict, stop and ask the founder rather than choosing a data-loss trade-off.