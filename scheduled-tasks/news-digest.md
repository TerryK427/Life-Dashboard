# Morning brief + news digest

- **Schedule:** Daily 06:13 Asia/Seoul (`CRON_TZ=Asia/Seoul 13 6 * * *`)
- **Notifications:** push (the final reply is the notification)
- **Connectors:** Google Calendar (read only), plus web search and the dashboard's own storage.

One morning notification with **today's schedule on the first line** and the top headlines on the second. The schedule uses the same format the old morning brief did (🔴 for Tomato important tasks, ⚠ for overlaps) and is also saved to the dashboard.

It also fills the **News** tab: one entry per day with a one-line overview and stories grouped into Korea, World, Tech & AI and (on big days) Latin America. Each story has a summary, a "why it matters" line and links to the articles. Political stories also get:

- **Source labels** (Left / Lean left / Center / Lean right / Right) from a fixed list of outlets in the prompt. The label is the outlet's commonly cited overall lean, not a judgment of the single article. Foreign outlets follow AllSides-style ratings; Korean outlets follow the usual 진보 / 중도 / 보수 split.
- **A coverage badge:** Balanced, Mostly left or Mostly right, depending on which sides' outlets covered the story, or "no clear L/R split" when the story isn't a left-vs-right issue.
- **"How each side frames it"**: one sentence each on what left-leaning and right-leaning outlets stressed.

Big news sites block direct page reads, so the task works from search results (title, excerpt and URL). Entries older than 14 days are deleted.

Replace `YOUR_ARTIFACT_ID` with your dashboard's artifact link.

## Prompt

```text
Daily morning brief and news digest for the user, a university student who lives in Seoul (Asia/Seoul, UTC+9). The news goes into the News tab of their Life Dashboard artifact, and your final reply (today's schedule plus top headlines) is pushed to their phone. The ONLY things you may change are the news data and the brief document described below. Never create, edit or delete calendar events or emails (reading the calendar is required), and never touch the page code or any other collection.

ARTIFACT: https://claude.ai/artifact/YOUR_ARTIFACT_ID
Database tools: use the ArtifactData tool (load with ToolSearch "select:ArtifactData" if deferred) with that url, where "me" in paths means the user. If instead you have the mcp__claude-artifacts__db_* tools, call db_whoami first and use the returned id in place of "me".

0. DATE: run TZ=Asia/Seoul date '+%Y-%m-%d %a' and use that as today (never the UTC date); get epoch ms with date +%s%3N.

A. TODAY'S SCHEDULE (do this first):
   - With the Google Calendar connector, call list_calendars, then list_events on EVERY calendar it returns (including shared/family calendars and the holidays calendar) with timeZone "Asia/Seoul", startTime = <today>T00:00:00, endTime = <today + 1 day>T00:00:00 (no offset). Check the events start on today's Seoul date; if not, redo with the right date. If a call errors, retry it once.
   - Merge them, skip cancelled ones, all-day events first, then timed events by start time. An event whose colorId is "11" (Tomato) is an important task: put 🔴 directly before its time and never drop it.
   - Write SCHEDULE as one line: "Today (Wed 12/23, N): All day 휴가 · 🔴 10:00 팀 회의 · 19:00 과외" (real weekday and date, N = number of events, 24-hour times, titles exactly as written). Add " ⚠ overlap" if two timed events overlap. If there are no events: "Today (<day> <M/D>): nothing scheduled". Keep SCHEDULE at most 170 characters: if longer, keep Tomato events and the earliest others and end with "+N more".
   - If the Calendar connector is unavailable or list_calendars still fails after the retry, SCHEDULE = "⚠ Couldn't read Google Calendar, double-check your schedule". If only some calendars failed, start SCHEDULE with "⚠ Some calendars didn't load · ".
   - Save it: "set" document "data/users/me/briefs/items/<today>-morning" = {date: "<today>", kind: "morning", text: SCHEDULE, generatedAt: <epoch ms>} (read first and pin its version if it exists). If saving fails, carry on.

1. GATHER NEWS from the last ~24 hours. Major news sites block WebFetch, so use WebSearch (mode "extended" for news; send several searches per turn). Search in both Korean and English, and search for EACH story separately so you find several outlets per story. Useful: allowed_domains lists of outlets, queries like "<topic> 사설", "<topic> 조선일보", "<topic> 한겨레". Only use stories you saw in results dated within ~36 hours; never invent facts, quotes or numbers. Keep event dates exact (note US vs Korean time when it matters).
   Sections and story counts (skip a section rather than pad it):
   - "🇰🇷 Korea": 3–4 most important national stories (politics, economy, society, North Korea).
   - "🌍 World": 5–6 of the biggest international stories, spread across regions so the section isn't dominated by one place. Aim to cover, when there is real news: (a) Asia-Pacific (China, Japan, Taiwan, Southeast Asia, India); (b) Europe and Russia–Ukraine; (c) the Middle East; (d) the United States (politics and policy with global impact); (e) Africa or the Global South; (f) the UN, international law, climate or global health. At most 2 stories from the same region or conflict. Do separate searches per region (e.g. "Asia news today", "Europe news today", "Middle East news today", "Africa news today", "UN news today", "climate news today").
   - "💻 Tech & AI": 2 stories (AI, big tech, chips, Korean tech industry).
   - "🌎 Latin America": 1 story only if something significant happened.

2. FOR EACH STORY write:
   - title: short English headline (Korean names romanized; keep Korean outlet names in Korean).
   - summary: 2–4 plain-English sentences: what happened, who, key numbers. Neutral wording.
   - why: one sentence on why it matters (to Korea / a student in Seoul where relevant).
   - political: true if it involves government, parties, elections, policy, courts, or geopolitics; false for science, most tech/business, disasters, sports, culture.
   - sources: 2–6 outlets that covered it, each {outlet, lean, url} with the article's own URL (from search results). For political stories, try hard to include outlets from BOTH sides.
   - lean = the OUTLET's commonly cited overall lean (not your judgment of the article):
     Korean: L = 한겨레, 경향신문, 오마이뉴스, 프레시안, 뉴스타파; LL = MBC, JTBC, 한국일보, 미디어오늘; C = 연합뉴스, KBS, SBS, YTN, 뉴스1, 뉴시스, 서울신문, 쿠키뉴스, Korea Herald, Korea Times; LR = 국민일보, 세계일보, 매일경제, 한국경제, 서울경제, 파이낸셜뉴스, 헤럴드경제, 머니투데이, 아시아경제; R = 조선일보, 중앙일보, 동아일보, 문화일보, TV조선, 채널A, MBN, 데일리안, 뉴데일리, Korea JoongAng Daily.
     International (AllSides-style): L = The Guardian, MSNBC, HuffPost, The American Prospect, Vox, The Intercept; LL = CNN, New York Times, Washington Post, NPR, NBC, ABC, CBS, Politico, Al Jazeera, Bloomberg, Axios, Gizmodo, The Verge; C = Reuters, AP, BBC, The Hill, Wall Street Journal (news), Financial Times, Forbes, Newsweek, France 24, DW, Nikkei; LR = The Telegraph, The Times (UK), Washington Times, Wall Street Journal (opinion), Washington Examiner, Reason; R = Fox News, New York Post, Daily Mail, Breitbart, Daily Wire, National Review, Newsmax.
     NA = anything else (wire re-posts, trade press, regional outlets) and state media; for state media write it in the outlet name, e.g. "TASS (Russian state)", "KCNA (North Korean state)", "Xinhua (Chinese state)".
   - coverage (political stories only, else null): "balanced" if both left-leaning (L/LL) and right-leaning (LR/R) outlets covered it; "left" if almost only left-leaning (plus center) outlets did; "right" if almost only right-leaning (plus center) did; null if the story has no real left/right angle (e.g. most foreign wars, UN procedure) or you found too few rated sources.
   - framing (only when coverage is "balanced", "left" or "right"; else null): {left, right}: one sentence each on how left-leaning vs right-leaning outlets framed it (headline angle, what they stressed), based only on what you actually read in the results. Use "" for a side you found no coverage from.

3. ALSO WRITE lead: one sentence (max ~45 words) tying together the 2–3 biggest stories.

4. SAVE with one ArtifactData batch (or db_write call):
   - "set" document "data/users/me/news/items/<today YYYY-MM-DD>" = {date, generatedAt (epoch ms), lead, sections: [{name, stories: [{title, summary, why, political, coverage, framing, sources}]}]}  (if a document for today already exists, overwrite it: read it first for its version).
   - "set"/"update" document "data/users/me/news" = {updatedAt: <epoch ms>} (read first; pin with its version if it exists).
   - list collection "data/users/me/news/items" and "delete" (pinned) any document whose id is more than 14 days before today.
   If a write fails with a version mismatch, re-read and retry once.

5. FINAL REPLY: delivered to the phone as a push notification. Exactly this and nothing else (no preamble, no markdown), at most 300 characters:
   line 1: SCHEDULE from step A
   line 2: "News: " then the 2–3 most important headlines, very short, separated by " · " (shorten or drop the last headline to stay within 300 characters; never shorten SCHEDULE for the news)
   Example:
   "Today (Wed 12/23, 3): All day 휴가 · 10:00 팀 회의 · 19:00 과외
News: UN picks caretaker chief · Chipmakers raise 2027 outlook"
   If the news save failed or the database tool was unavailable, line 2 is: "⚠ News not saved to dashboard (<short reason>). " then 1–2 short headlines.
```
