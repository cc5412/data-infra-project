# Architecture note

<!--
Final project. Keep this to ONE page: about 400–500 words plus the diagram.
Write it for a smart reader who has never seen your project, like a planner in a city agency.
Fill in every ____ and replace the (notes in brackets).
-->

**Project:** Manhattan Community Board 3 Street Safety: car crashes and 311 service requests

**App:** https://nyc-car-crashes.streamlit.app/  

**Repo:** https://github.com/cc5412/data-infra-project

**Who it's for and what it answers:** Manhattan CB3 staff and community members who want to know where crashes and traffic-related 311 complaints cluster in the Lower East Side, East Village and Chinatown.

## The system

```
[ Source: NYC Open Data (Socrata) API: Motor Vehicle Collisions + 311 Service Requests ]
        │  pulled daily at 11:17 UTC (about 6 AM New York) by GitHub Actions (pipeline.py + project.toml)
        │  each crash is tagged in_cb3 (True/False) using the CB3 boundary file
        ▼
[ Checks: 11 rules ]──── any fail ──► run stops, red X, nothing published
        │  all pass
        ▼
[ MotherDuck: 13 tables ]  (clean tables: car_crashes, requests_311; analysis: cb3_daily_crash_vs_311, cb3_complaint_crash_proximity)
        │
        ▼
[ Streamlit app ]◄────► [ Gemini (gemini-3.5-flash-lite) writes SQL from docs/data_dictionary.md ]
        │
        ▼
[ Someone asks: "Do CB3 crashes and chronic speeding complaints happen on the same days?" ]
```

## Three decisions and their tradeoffs

Pick three decisions you actually made. Good places to look: how much data to pull and how often; what "ready" means (a check and its threshold); which analysis tables to build; how you described a tricky column; what you send to the AI.

| Decision | What I chose | What I didn't choose | The tradeoff: what I gained, what I gave up |
|---|---|---|---|
| 1 | Pull crashes citywide and tag each with an `in_cb3` flag (point-in-polygon check against the CB3 boundary file), plus separate `cb3_` tables | Filtering to CB3 at the API, by ZIP code or a bounding box | Gained: citywide questions still work, the boundary is exact, and the AI can't forget a filter on the `cb3_` tables. Gave up: a faster pull and smaller raw_crashes table, stuck with a slower workflow and larger table than CB3 needs. |
| 2 | Pull data from the last 180 days, which is fully replaced each day | 365 days, or 30 days | Gained: about 180 daily points (roughly 6 months), enough for a correlation to mean something, and the API answered reliably. Gave up: seasons and year-over-year questions. A one-year pull hit repeated server errors and the GitHub workflow timed out, while 30 days seemed too short of a time frame to be useful in a dashboard. |
| 3 | Leave out 'Truck Route Violation' descriptor | Keep every Traffic descriptor | Gained: descriptor was over 80% of complaints in a year, so speeding, stoplight, noise and curb complaints are no longer drowned out in counts and percent-of-total tables, and the pull is smaller. Gave up: 311 totals for CB3 understate traffic complaints. |

## What it handles well, and what it can't do

**Handles well:** Ranking and count questions that a prebuilt table answers directly, such as "Which streets in CB3 had the most crashes and injuries?" (cb3_crashes_by_street). Every answer shows the SQL and rows behind it, so a reader can check it.

**Known limits:**
1. CB3 crash counts are minimums, because crashes with no coordinates can't be placed inside the boundary. The lack of precise geodata in every cell in both data sets makes it difficult to determine the precision of the analysis tables for CB3.
2. A 311 date is when someone reported a problem, not when it happened. This ultimately makes the correlation tables a bit meaningless... which I realized after the fact.
3. The 311 has been limited to specific columns, so an individual familiar with this sort of data may ask about details that are not included in the pulled data or in any of the tables. Even then, the AI seems hesitant to use the clean tables to answer questions about basic aggregate counts. For example, it could not answer "What street had the most 311 complaints?" until I added "Use requests_311 and do total counts by street_name" after my question.

## What leaves my control

With each question, the app sends Google's Gemini the question, the table and column names, the full data dictionary, my extra instructions, and up to 50 result rows. That is acceptable here because everything is public NYC Open Data, and the app says so. Before using non-public data I would move to a paid tier with data-use terms that bar training on my content, and remove or aggregate sensitive columns.

## AI use

I used Claude (Anthropic) throughout as a coding and review partner. It drafted the code that tags crashes with the CB3 boundary, the SQL for the joined and correlation tables, the app.toml instructions, and it helped me debug API errors and audit my files. I made the design decisions (citywide data with a flag, the 180-day window, the complaint types, the 50 meter radius), ran everything in my own Codespace, and edited the results.