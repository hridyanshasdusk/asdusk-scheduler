# asdusk-scheduler
Calls asdusk.com's scheduled endpoints on a timer (meeting reminders every 10 minutes, mailbox check every 30 minutes).
Auth is a repository secret. No application code lives here. A failed run means a reminder or mail check failed; GitHub emails the owner.
