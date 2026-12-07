Metadata
name
scheduled-letters
description
Use when implementing or changing scheduled letter availability, saved timezones, opening-date calculations, reminders, notifications, scheduled jobs, or notification retries.
Scheduled Letters and Notifications
Load when
Load automatically when a task touches:
Scheduling or rescheduling a letter.
Opening-date and timezone calculations or early-access restrictions.
Three-day reminders or opening-date notifications.
Supabase Cron, Edge Functions, scheduled processing, or notification retries.
Preventing duplicate notifications for the same scheduled event.
Skip when
Skip for immediate-availability letters and unrelated features that do not change scheduling, date calculations, or notifications.
Instructions
Read the PRD requirements for scheduled opening and notifications. Treat the PRD as authoritative for product behaviour.
Save the timezone that applies when the user schedules the letter. Do not silently replace it with the device's current timezone when the user travels or changes device settings.
Make the letter available at 00:00 at the start of the selected date in the saved timezone. Do not add a time picker; the PRD defines date-based scheduling.
Calculate the three-calendar-day reminder using the saved timezone. If the letter is created or rescheduled too late for the reminder, skip the reminder and retain the opening notification.
Keep letter availability independent of email delivery. A failed email must not prevent the letter from becoming available in the user's account.
Create the in-app opening notification and attempt email delivery as required by the PRD. Never include letter text or pictures in notification content or previews.
Make scheduled processing safe to retry. Track whether each scheduled event has already been handled so normal retries do not create duplicate in-app notifications or repeated emails. Keep availability processing independent from notification-delivery success.
Keep the schedule and notification logic consistent if a letter is edited or rescheduled. Do not change the opening date unless the user makes an eligible change.
Test timezone changes, date boundaries, late scheduling, early access, email failure, retries, and duplicate-event handling. Report any provider or free-tier limitation rather than introducing a paid service.
Done checklist
The scheduled timezone is saved and remains attached to the letter.
The letter opens at the required local date boundary.
The reminder is sent only when the three-day timing is eligible.
Email failure does not block letter availability.
In-app notifications are created as required and contain no private content.
Normal retries do not create duplicate notifications for the same event.
Early access is prevented until the scheduled opening date.
Relevant date, timezone, retry, and failure tests pass, or blockers are reported.
Example
A user schedules a letter while in Nigeria, then travels and changes their phone's timezone. The letter must still open at midnight in the timezone saved when it was scheduled.