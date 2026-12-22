# Scheduled tasks

These prompts run as **Claude scheduled tasks** in the cloud, so nothing has to be running on the laptop. Each run starts a fresh Claude session (the calendar and email tasks with the Google Calendar and Gmail connectors).

| Task | Schedule (Asia/Seoul) | Cron | Delivers |
|---|---|---|---|
| [Weekly preview email](weekly-preview-email.md) | Sundays 19:41 | `CRON_TZ=Asia/Seoul 41 19 * * 0` | Email to my own address |
| [Morning brief + news digest](news-digest.md) | Daily 06:13 | `CRON_TZ=Asia/Seoul 13 6 * * *` | Push: today's schedule + top headlines; News tab |

The times sit a few minutes before the hour (20:00) or off the hour (06:13) because runs at exactly :00 can be delayed when servers are busy.

All are read-only except the weekly task, which sends exactly one email to one fixed address, and the morning brief + news digest, which reads the calendar and writes only to the dashboard's own news and brief storage.

The separate 05:47 morning brief and 21:44 tomorrow preview were retired in December 2026: their runs worked, but their phone notifications stopped arriving (short read-only runs seemed to get no push), so today's schedule now rides on the news notification, which does arrive.
