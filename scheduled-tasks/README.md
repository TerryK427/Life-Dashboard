# Scheduled tasks

These prompts run as **Claude scheduled tasks** in the cloud, so nothing has to be running on the laptop. Each run starts a fresh Claude session (the calendar and email tasks with the Google Calendar and Gmail connectors).

| Task | Schedule (Asia/Seoul) | Cron | Delivers |
|---|---|---|---|
| [Morning brief](daily-brief.md) | Daily 05:47 | `CRON_TZ=Asia/Seoul 47 5 * * *` | Push: today's events |
| [Tomorrow preview](daily-brief.md) | Daily 21:44 | `CRON_TZ=Asia/Seoul 44 21 * * *` | Push: tomorrow's events |
| [Weekly preview email](weekly-preview-email.md) | Sundays 19:41 | `CRON_TZ=Asia/Seoul 41 19 * * 0` | Email to my own address |
| [Morning news digest](news-digest.md) | Daily 06:13 | `CRON_TZ=Asia/Seoul 13 6 * * *` | News tab + push: top 3 headlines |

The times sit a few minutes before the hour (6:00, 22:00, 20:00) because runs at exactly :00 can be delayed when servers are busy.

All are read-only except the weekly task, which sends exactly one email to one fixed address, and the news digest, which writes only to the dashboard's own news storage.

The morning brief and tomorrow preview share one prompt, [daily-brief.md](daily-brief.md): each task fills in "today" or "tomorrow" from the table at the top of that file.
