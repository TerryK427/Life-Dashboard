# Morning news digest

- **Schedule:** Daily 06:13 Asia/Seoul (`CRON_TZ=Asia/Seoul 13 6 * * *`)
- **Notifications:** push (the final reply is the notification)
- **Connectors:** none. It uses web search and the dashboard's own storage.

Fills the **News** tab: one entry per day with a one-line overview and stories grouped into Korea, World, Tech & AI and (on big days) Latin America. Each story has a summary, a "why it matters" line and links to the articles. Political stories also get:

- **Source labels** (Left / Lean left / Center / Lean right / Right) from a fixed list of outlets in the prompt. The label is the outlet's commonly cited overall lean, not a judgment of the single article. Foreign outlets follow AllSides-style ratings; Korean outlets follow the usual 진보 / 중도 / 보수 split.
- **A coverage badge:** Balanced, Mostly left or Mostly right, depending on which sides' outlets covered the story, or "no clear L/R split" when the story isn't a left-vs-right issue.
- **"How each side frames it"**: one sentence each on what left-leaning and right-leaning outlets stressed.

Big news sites block direct page reads, so the task works from search results (title, excerpt and URL). Entries older than 14 days are deleted.

Replace `YOUR_ARTIFACT_ID` with your dashboard's artifact link.

## Prompt

```text
Daily morning news digest for the user, a university student who lives in Seoul (Asia/Seoul, UTC+9). It goes into the News tab of their Life Dashboard artifact, and your final reply is pushed to their phone. The ONLY thing you may change is the news data described below. Never touch the calendar, email, the page code, or any other collection.

ARTIFACT: https://claude.ai/artifact/YOUR_ARTIFACT_ID
Database tools: use the ArtifactData tool (load with ToolSearch "select:ArtifactData" if deferred) with that url, where "me" in paths means the user. If instead you have the mcp__claude-artifacts__db_* tools, call db_whoami first and use the returned id in place of "me".

0. DATE: run TZ=Asia/Seoul date '+%Y-%m-%d %a' and use that as today; get epoch ms with date +%s%3N.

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

5. FINAL REPLY: delivered to the phone as a push notification. Exactly one line, under 200 characters, no markdown, no preamble: "News <M/D>: " then the 3 most important headlines, very short, separated by " · ", e.g.
   "News 12/21: Trump ties USFK to trade deficit · Campus assemblies spread over chief justice impeachment · UN picks caretaker chief"
   If the save failed or the database tool was unavailable: "⚠ Couldn't update today's news on the dashboard (<short reason>). Headlines: <2 short headlines>".
```
