# Life Dashboard

**English** · [한국어](README.ko.md)

> **Made with AI.** The code in this repository was written by Claude (Anthropic).
> The idea, requirements, design decisions, testing and debugging are mine.
> I keep this repo as a record of how I use AI to build tools for myself, not as a sample of code I wrote by hand.

A personal dashboard that pulls my Google Calendar and Gmail into one dark, quiet page. The page opens on its own when I sign in to my laptop. It comes with three scheduled check-ins: a push in the morning, a push the night before, and a weekly email on Sunday.

## What it does

| Part | What it is | Where it runs |
|---|---|---|
| **Dashboard** | Four tabs. **Dashboard**: today's events as a to-do list (time, color, details), the next 7 days, key emails, a heads-up list, a to-do list, a free-time finder and a sticky note. **News**: the morning news digest. **Opportunities**: lists of hackathons, 1–2 day part-time gigs, scholarships, extracurricular programs, and contests and internships. **Career**: a mindmap and resume tracker. Tab / Shift+Tab switches between them | Claude artifact, reading Calendar and Gmail live each time it opens |
| **Laptop launcher** | Opens the dashboard as an app window about 5–10 seconds after Windows sign-in | Windows Startup folder |
| **Weekly preview** | Email every Sunday at 19:41 with the week ahead, organized by day | Claude scheduled task (cloud) |
| **Morning brief + news** | One push at 06:13: today's schedule on the first line, top headlines on the second; also fills the News tab and labels political sources left / center / right | Claude scheduled task (cloud) |

Rules I asked for:
- Events colored **Tomato** in Google Calendar are important tasks. They show in red on the dashboard, get a 🔴 in pushes and are listed first in the weekly email.
- Emails that contain **"Important"** or **"중요"** are highlighted. Promotional email is left out.
- Everything is read-only. Nothing creates, changes or deletes events or emails. The one exception is the weekly email, which goes only to my own address.

```mermaid
flowchart LR
  GC[(Google Calendar)] --> D
  GM[(Gmail)] --> D
  D[Dashboard<br/>Claude artifact] --> L[Laptop<br/>opens at sign-in]
  GC --> T[Scheduled tasks<br/>Claude, cloud]
  GM --> T
  T -->|05:47 push| P[Phone]
  T -->|21:44 push| P
  T -->|Sun 19:41 email| E[My inbox]
```

## How it was built

I built this over two days by describing what I wanted to Claude, testing the result on my own laptop and phone, and reporting back what was wrong. These were my requests, in order:

1. **The idea.** I wanted a "life dashboard" connected to my calendar and email. Nothing should depend on me starting it, so the reports became cloud scheduled tasks and the dashboard became a page that opens on its own.
2. **The spec.** A simple dark design that doesn't get overwhelming; widgets for today, the week, key emails, heads up and a sticky note; pushes at 6:00 and 22:00; and a Sunday 20:00 email to myself.
3. **Bug: it didn't open at startup.** I restarted and nothing happened. The first launcher started the browser before the network was ready. The fix waits for the network, turns the item on in Windows' Startup apps list, and writes a log so the next failure can be diagnosed.
4. **Feature: Tomato = important.** I color important tasks Tomato in Google Calendar, so I asked for that to carry through to the dashboard, the pushes and the email.
5. **Bug: no push on my phone.** I asked for a manual test run, so I could tell apart whether the task failed or my phone's notification settings were the problem.
6. **Bug: the morning push showed yesterday's events.** The cause was time zones. 05:47 in Seoul is 20:47 the previous day in UTC, and the task worked out "today" from the server's UTC clock. Now every task gets the date in Asia/Seoul time first and checks the events against it.
7. **Limitation: calendar colors.** Events that use their calendar's default color showed as "Default". The Calendar connector reports colors set on single events, but not each calendar's own color. I gave the three calendar colors once, and they are now listed in the page.
8. **Feature: a color key.** I color-code my calendar by category (tutoring, activities, assignments, personal, notices), so I asked for a key next to Today's list, grouped into larger categories. Six of my colors (Pistachio, Pumpkin, Cocoa, Mango, Birch, Eucalyptus) turned out to be calendar-only colors that a single event can't use. At first I had my upcoming events recolored with the closest event colors as stand-ins. When I saw the change in Google Calendar itself, I had it reverted. Now Google stays exactly as I set it. The dashboard sorts each event by its own color, or by its title when it has none, and draws it in my real colors.
9. **Feature: a free-time finder.** I asked for a small month calendar where I can pick any day and see everything on it, plus my free blocks. My class times aren't in Google Calendar, but I'm never free during them. So they're stored only inside this widget. They count as busy there, never show up anywhere else, and stop after the last day of the semester.
10. **Feature: a drop box.** I wanted a place to drop files and text on one device and pick them up on another, deleted after a time I choose. Claude pages can only store a few file types and download a few extensions, so other files (like .hwp) are stored as text and rebuilt on download, and files with unsupported extensions come back inside a .zip. I had it tested to make sure every file comes back byte-for-byte identical.
11. **Fix: uploads from my phone.** Tapping the drop box on my phone did nothing. The fix made the real file button cover the whole drop area and had the page say why when uploads are blocked. In the end the Claude phone app itself blocks file pickers, so I upload from my phone's browser instead.
12. **Feature: a to-do list.** Tasks with a group (과제, 시험, 알바, 그 외), titled with today's date. Unfinished tasks carry over to the next day. Crossed-out tasks are stored out of sight at midnight, can be brought back, and are deleted 24 hours later. It works from timestamps, so it holds even if the dashboard was closed at midnight. Later I added an optional due date, typed as MM/DD rather than picked from a calendar, which shows as "Due today", "D-14" or "Overdue" and sorts the closest deadlines first.
13. **Fix and limit: notifications.** I asked for a second evening push for to-dos due in 2 days. Testing showed two problems: the evening brief arrived twice (it was sent through two routes). My first fix kept the wrong route, and the next night's pushes never arrived, so the runs now send their own push exactly once, and the scheduled runs can't read the dashboard's storage, so they never saw my to-dos. Instead of copying tasks into my Google Calendar, I chose to show D-2 tasks in the dashboard's Heads up, with no push.
14. **Feature: a hackathon list.** I wanted the hackathons open for applications in Seoul and Gyeonggi (ones farther away only if they have a very high prize, are entry level, take a single day or have an interesting twist), with name, dates, host and topic, each linking to its recruitment notice (모집공고). A Claude page can't browse the web on its own, so Claude reads the notices on sites like Linkareer and Event-us when I ask and saves the list in the dashboard's private storage. The page shows open ones first, sorted by deadline, warns when a deadline is three days or less away, hides closed ones behind a toggle, and says when the list was last checked.
15. **Fix: pushes stopped arriving.** Two runs in a row showed "Push failed" instead of my schedule: the runs could read my calendar, but the push tool they used was no longer there. The "run finished" notification, though, reached my phone every time. So the runs now put the brief itself in that notification and use no separate push at all. If Google Calendar can't be read, the message says Claude's connectors are failing and tells me to double-check my schedule, instead of telling me to reconnect.
16. **Feature: a "Me" tab with a mindmap and a resume tracker.** I wanted one place that shows what's going on in my life right now, and a running list of my activities so I never have to dig for them when filling out an application. The mindmap puts me in the center with a branch for each area. Branches I mark with a ★ feed the resume: when I complete one, a confirm card opens pre-filled so I can add my role and result. The resume has a University tab and a High School tab, sorts entries into six categories (education, activities, awards, projects, experience, languages), keeps each one in Korean and English, can be filled by typing a sentence that Claude sorts into fields, and can be copied as text or printed to PDF.
17. **Redesign: the mindmap as a tree of life domains.** The first mindmap felt unorganized, so I wrote out the structure I actually wanted: five life domains (academics, work, career, leadership, personal growth), each nesting categories, projects or organizations, and milestones, focused on big milestones rather than day-to-day tasks. The map now drills down: click a node to make it the center, with a breadcrumb back up, and on a phone it becomes a folding outline. Just for fun, the ring can be grabbed and spun around the center like a disc, and it coasts when let go. A ★ comes in two kinds: on one thing (an organization) it makes that node a resume entry; on a group (projects, hackathons, scholarships) it makes each item inside its own entry. Finishing a milestone anywhere below adds it to that entry as a result line instead of creating a duplicate.
18. **Cleanup: removing what I didn't need.** I had Claude list every redundancy in the project without deleting anything, then picked what to cut: dead code left behind by earlier versions, styles defined twice, three copies of the same "click again to delete" logic, two near-identical task prompts (now one template), the D-n countdown in the to-do list (Heads up already warns two days ahead), and the drop box, which I wasn't using.
19. **Feature: a list of 1–2 day part-time gigs.** Below the hackathons there's now a list of short gigs (단기 알바) in Seoul and Yongin: event staff, interpreting and translation, exam proctoring and research panels, and promo or retail days. Claude interviewed me first about the kinds of work, the days, the minimum pay, and what to leave out (Coupang and other warehouse work, kitchen or serving shifts, overnight work, and anything that needs training or a certificate). Remote translation counts and gets an "Online" tag. Each row shows the type, the work dates with weekdays, hours, place, the language needed, and pay. Clicking a row opens the posting, and finished gigs drop off by themselves. Claude refreshes the list when I ask. Fewer postings fit than I expected, since most short-term listings are warehouse jobs, so the card also links to the boards to check directly.
20. **Reorganized into three tabs.** The hackathon and gig lists moved off the main dashboard into their own **Opportunities** tab, and the "Me" tab was renamed **Career**. Pressing Tab now switches to the next tab (Shift+Tab goes back, and it wraps around), so I can flip between them from the keyboard. While I'm typing in a box, like a to-do or the sticky note, Tab still moves between fields as usual. The page remembers which tab I was on.
21. **Feature: scholarships, extracurriculars, and contests & internships.** I remembered there was one more thing I wanted next to the hackathons and gigs, and Claude helped me pin it down with a few options. It turned out to be three: scholarships (national, foundation and university ones, only those I'm actually eligible for), extracurricular programs and supporter groups (international/UN, IT/AI/game dev, and language/culture), and contests plus internships (dev internships and international-organization internships, mainly winter/summer-break ones). Each list shows who can apply, the deadline with the weekday, the activity period, what you get, and a status like "Due in 2d", sorted by deadline, with "Find more" links to the boards. The Sunday scheduled task that refreshes the hackathon and gig lists now refreshes these three too.

22. **Feature: a morning news digest with political-lean labels.** I wanted the important news summarized every morning, and for political stories, to see whether the sources lean left, right or center. Every morning at 06:13 a scheduled task searches the news in Korean and English, picks the top stories (Korea, a world section spread across regions, tech and AI), and writes a short summary and a "why it matters" line for each into a new **News** tab, then pushes the top 3 headlines to my phone. To keep the labels from being the AI's opinion, each source is labelled by its outlet's commonly cited lean from a fixed list (AllSides-style ratings for foreign outlets, the usual 진보 / 중도 / 보수 split for Korean ones). From that, each political story gets a badge (Balanced, Mostly left or Mostly right coverage), a bar showing which sides covered it, and a fold-out comparing how each side framed it. Big news sites block direct page reads, so the task works from search results, and the page explains these limits in a "How the labels work" note. ‹ › buttons go back through the last 14 days.
23. **Fix: the morning and evening pushes stopped arriving.** Around December 20 the 05:47 morning brief and 21:44 tomorrow preview stopped reaching my phone, while the new morning news push still did. Claude checked: every run finished, read my calendar fine and wrote the right message, so only the notification was being dropped. Recreating both tasks from scratch and making them save their message to the dashboard didn't help, and I couldn't find a setting or policy change that explained it; the best guess is that very short, read-only runs aren't treated as worth a notification. So I merged them: the 06:13 news notification now starts with today's schedule (same format, 🔴 for important tasks) and puts the headlines underneath, and I deleted the separate morning brief and tomorrow preview.

What I take from this: the AI wrote the code quickly, but every bug above was found by using the thing for real. The AI's tests didn't catch any of them. Most of my work was in deciding what it should do and noticing when it didn't.

## Repository layout

```
dashboard/
  life-dashboard.html        The dashboard page (Claude artifact)
windows/
  Install Life Dashboard.cmd Double-click once to add the launcher to Startup
  install.ps1                Creates the Startup shortcut and turns it on
  launch.ps1                 Runs at sign-in: waits for the network, opens the page
  Remove from Startup.cmd    Undo
scheduled-tasks/
  README.md                  Schedules and cron expressions
  weekly-preview-email.md    Prompt for the Sunday email
  news-digest.md             Prompt for the 06:13 morning brief + news digest
```

## Setting it up yourself

This is not a standalone web app. The page uses Claude's artifact runtime (`window.claude.use("mcp")`) to read Calendar and Gmail through the viewer's own connectors. If you open the HTML file directly in a browser, the sections stay empty.

1. In claude.ai, connect the **Google Calendar** and **Gmail** connectors.
2. Ask Claude to publish `dashboard/life-dashboard.html` as an artifact with these capabilities:
   `mcp` (Google Calendar: `list_calendars`, `list_events`; Gmail: `search_threads`), `db`, `user`, `downloads` and `sample`.
   Then replace the placeholder calendar IDs in `CAL_COLORS` with your own and set their colors.
3. Ask Claude to create the scheduled tasks from the files in `scheduled-tasks/`. Replace `YOUR_EMAIL@gmail.com` and `YOUR_ARTIFACT_ID`, and adjust the time zone if you are not in Seoul.
4. On Windows, put your artifact link in place of `YOUR_ARTIFACT_ID` in `windows/install.ps1` and `windows/launch.ps1`, keep the folder somewhere permanent and double-click `Install Life Dashboard.cmd`.

## Limitations

- The page only works inside Claude, signed in to the account that owns the connectors.
- Each calendar's own color has to be entered by hand (see above).
- Data that exists only on a phone (texts, local reminders) is not reachable. Anything synced to Google is.
- The launcher opens the dashboard at sign-in or restart, but not when the laptop wakes from sleep.

## Credits

- **Code:** written by [Claude](https://claude.ai) (Anthropic), through conversation.
- **Idea, requirements, design decisions, testing, debugging:** me.
