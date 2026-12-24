# Week 2: AI Daily News Digest (n8n + Gemini)

MRS AI & Workflow Automation Internship, Task 02. Built by Jude ([YOUR NAME]).

**Demo video:** [PASTE VIDEO LINK] | **LinkedIn post:** [PASTE POST LINK]

---

## 1. Explanation (what and why)

**Problem.** MRS posts about AI, so someone has to read the AI news every day. That is slow, and the same story shows up on many sites.

**Solution (5 lines).**
1. A schedule starts the workflow every morning at 07:00 (Asia/Karachi).
2. It reads three RSS feeds (Hugging Face, arXiv cs.AI, MIT Technology Review AI) and the Hacker News search API.
3. A Code node makes every story look the same, drops old and sponsored posts, and removes repeats by link.
4. Gemini picks the 5 most important stories from that list only (no invented links) and writes one simple sentence for each.
5. The digest is sent to Telegram and email, and one row (date, number of stories) is added to a Google Sheet.

**Flow diagram.**

```mermaid
flowchart LR
    T[Daily 07:00] --> A[RSS Hugging Face]
    T --> B[RSS arXiv]
    T --> C[RSS MIT Tech Review]
    T --> D[HN Search] --> E[Split HN Hits]
    A --> M[Merge Sources]
    B --> M
    C --> M
    E --> M
    M --> N[Normalise Items]
    N --> R[Remove Duplicates] --> S[Sort Newest First] --> L[Limit 25] --> G[Aggregate Items]
    G --> I{No News?}
    I -- yes --> X[No News Message]
    I -- no --> AI[Gemini Top 5] --> F[Format Digest]
    X --> Z[Digest Ready]
    F --> Z
    Z --> TG[Send Telegram]
    Z --> EM[Send Email]
    Z --> LG[Log to Sheet]
```

Canvas screenshots: `screenshots/01-canvas-before-run.png` and `screenshots/02-canvas-successful-run.png` (green ticks, item counts on every line).

---

## 2. Implementation (how I built it)

**Platform and accounts:** n8n (self-hosted, started with Node.js on my laptop), Google Gemini free API key (Google AI Studio), Telegram bot (BotFather), Gmail OAuth, Google Sheets OAuth. All free.

**Nodes, and why each one is there:**

| # | Node | What it does | Why |
|---|---|---|---|
| 1 | Daily 07:00 (Schedule Trigger) | Starts the run every day at 07:00 | The task wants a ready digest each morning |
| 2-4 | RSS Hugging Face / arXiv / MIT (RSS Read) | Download the newest articles from each feed. On Error = Continue | One node per feed, so a dead feed does not stop the run |
| 5 | HN Search (HTTP Request) | Asks the Hacker News API for the 15 newest "artificial intelligence" stories. Retries 3 times | Free news API, no key, updates all day |
| 6 | Split HN Hits (Split Out) | Turns the `hits` list into one item per story | Matches the one-story-per-item shape of the feeds |
| 7 | Merge Sources (Merge, Append, 4 inputs) | Joins all four sources into one stream | One place to clean everything |
| 8 | Normalise Items (Code) | Makes `title, link, source, date`; drops items older than `HOURS`, sponsored posts and error items; returns one `empty: true` marker item if nothing is fresh | Different sources use different field names; it also keeps the prompt small for Gemini's free tier |
| 9 | Remove Duplicates | Keeps one item per `link` | The same story can appear in several feeds |
| 10 | Sort Newest First (Sort) | Sorts by `date`, descending | So the limit keeps the freshest stories |
| 11 | Limit 25 | Keeps the first 25 | Keeps the prompt small |
| 12 | Aggregate Items | Packs all items into one list called `data` | Gemini needs one list, not 25 separate items |
| 13 | No News? (IF) | Checks for the `empty` marker | Gives a friendly message instead of silently stopping on an empty day |
| 14 | No News Message (Set) | Builds the "no news today" digest and `itemCount = 0` | The required no-news path |
| 15 | Gemini Top 5 (Basic LLM Chain) + Gemini Chat Model | Chooses 5 stories and writes one sentence each. Temperature 0.2, retries 3 times | Low temperature keeps it careful; retry covers free-tier overloads |
| 16 | Format Digest (Set) | Adds a dated header, cuts the text at 3,900 characters, sets `itemCount` | Telegram's limit is 4,096 characters |
| 17 | Digest Ready (No Operation) | Meeting point for both paths | Telegram, email and the log all read from one place |
| 18 | Send Telegram | Sends the digest as plain text (no Parse Mode) | Plain text avoids "can't parse entities" errors |
| 19 | Send Email (Gmail) | Emails the digest | Second delivery channel required by the task |
| 20 | Log to Sheet (Google Sheets, Append) | Adds `date` and `items` to the `News Log` tab | The task's log requirement |

**Important settings and expressions:**
- Workflow timezone: `Asia/Karachi`.
- Code node: `const HOURS = 36;` (I used larger values such as 168 while testing).
- Remove Duplicates: Compare = Selected Fields, field `link`.
- Aggregate: All Item Data into one list, output field `data`.
- IF condition: `{{ $json.data.some(i => i.empty === true) }}` is true.
- Prompt variable: `{{ JSON.stringify($json.data) }}`.
- Message text: `{{ $json.digest }}`.

**AI prompt used:**

```
You write a daily AI news digest for beginners.
From the JSON list below choose the 5 most important stories. For each give: number, title, one simple sentence, link.
Use ONLY items from the list. Do not invent links. If fewer than 5 items, use all.
Write plain text only: no markdown, no asterisks, no bold.

{{ JSON.stringify($json.data) }}
```

---

## 3. Documentation (how someone else can run and test it)

**Import:** n8n, Workflow menu, Import from File, choose `workflow/T02_AI_News_workflow.json`. No credentials are stored in the file. Then:
1. Select your own credentials on Gemini Chat Model, Send Telegram, Send Email and Log to Sheet.
2. Replace the placeholders: `PASTE_YOUR_TELEGRAM_CHAT_ID`, `PASTE_YOUR_EMAIL`, `PASTE_YOUR_SPREADSHEET_ID`.
3. Create a Google Sheet with a tab named `News Log` and headers `date`, `items`.
4. Pick a Gemini Flash model in the Gemini Chat Model node.
5. Open Workflow Settings and check the timezone is `Asia/Karachi`.
6. Click Execute workflow, then Publish.

**Test data:** `test-data/sample-normalised-output.json` is a trimmed sample (11 of 759 items) of the Normalise Items output from one test run, using public headlines only. It was recorded before the source-label fix described below, so RSS items show `"source": "feed"`.

**Test results:**

| Test | Expected | Actual | Pass |
|---|---|---|---|
| Normal run | Digest with 5 stories and working links on Telegram and email; one new sheet row | Telegram and Gmail both received the digest (screenshots 03 and 04) and the News Log gained a row with `items = 25` (screenshot 05) | Yes |
| One feed URL broken on purpose | Digest still arrives | I changed the Hugging Face URL to `feed.xmlx`. The node showed `Request failed with status code 404` and "Execution will continue even if the node fails" (screenshot 06). The digest still arrived by email with stories from the other sources (screenshot 07) | Yes |
| Same story in two feeds | Appears once | No repeated links occurred in this run (759 items before and after Remove Duplicates), so the node was not tested on real repeats. Each link appears once in the digests | Not triggered |
| No new items | "No new AI news" message, log row shows 0 | [Run with `HOURS` = 0.001 and write what you saw, or write "not tested"] | [ ] |
| Scheduled run | Runs by itself at the set time | [Write what you saw, or write "not tested"] | [ ] |

Screenshots are in `screenshots/`.

**Errors I faced and how I fixed them:**

| Problem | Cause | Fix |
|---|---|---|
| Browser showed "site can't be reached" while testing feeds | Two feed links were pasted into one address bar (`...rss/%20and%20https://...`) | Tested one URL per tab |
| Google AI blog feed still timed out on its own | My network could not reach that site | Replaced it with the MIT Technology Review AI feed |
| arXiv feed had no items on one day | arXiv publishes nothing on weekends (`skipDays` in the feed) | Kept it; the workflow still works when one source is empty |
| Half of the MIT feed was advertising | Items are tagged `sponsored` | The Code node skips sponsored items |
| Telegram `getUpdates` returned 404 `Not Found` | The request URL was built wrongly (not the bot itself) | Rebuilt the address as `https://api.telegram.org/bot<TOKEN>/getUpdates` with no brackets or spaces [edit if your cause was different] |
| Every RSS item showed `source: feed` in the output | The Code node used `new URL(link)`, which did not work in the Code node, so it fell back to the default label | Replaced it with a simple pattern that reads the domain from the link (`huggingface.co`, `arxiv.org`, `technologyreview.com`) |
| Digest header and sheet date showed the previous day | No workflow timezone was set, so n8n used its default (America/New_York) | Set Workflow Settings, Timezone to `Asia/Karachi` |
| An empty list could stop the workflow silently | Nodes after an empty result do not run | The Code node returns one `empty: true` item and an IF node sends a "no news" message |

**Limits and next improvements:**
- Runs only while my laptop and n8n are on.
- Free Gemini and Telegram limits apply; Gemini can return temporary overload errors (the node retries 3 times).
- "Most important" is Gemini's judgement, not a measured score.
- arXiv posts hundreds of papers at the same moment, so they can crowd the top 25 after sorting by date. A per-source cap would balance the list.
- Next: remember stories already sent so none repeats the next day; turn each digest line into a post idea (Task 4).

---

## 4. Links
- LinkedIn post: [PASTE LINK]
- Demo video: [PASTE LINK]
- Submitted on the portal: [yes, date]
