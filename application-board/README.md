# Application Board

Tracks every job application and recruiter email on a Trello board, 4 times a day.

- Board: https://trello.com/b/jg6lp94Z/job-applications-board (private)
- Runs: Mon-Fri at 8:36, 11:36, 14:36, 17:36 America/New_York (just before 9, noon, 3, 6 ET) (Claude scheduled task "Application board sweep")
- Mail checked: bchamp248@gmail.com and bhuvansarakam@gmail.com (Gmail connector)
- Tracker of record for applications: Google Sheet "Bhuvan - Job Search Tracker 2026" (id 1nzEXfnZHLe3H5KG5X88ISvh_YUWNI4-8salaqvcNUAM)

## Lists (names are matched by the runbook; do not rename)

1. `1 Applied - waiting` - application sent, no reply yet
2. `2 Reply received - needs response` - recruiter or employer wrote, no answer from Bhuvan yet
3. `3 Responded - in conversation` - Bhuvan (or the sweep) answered; waiting on them
4. `4 Interview` - interview requested or scheduled
5. `5 Untouched 5+ days - follow up` - no activity for 5+ calendar days
6. `6 Closed - rejected / offer / skipped`

Files: `RUNBOOK.md` (exact instructions the sweep follows), `HANDOVER.md` (how to maintain this), `REPLY_TEMPLATES.md`.
