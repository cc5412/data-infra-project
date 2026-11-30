# App evaluation

<!--
Lab 5. Ask your app five questions and judge each answer like an editor would.
Use your findings (docs/findings.md) for the first three: you already know the right answer,
so you can tell whether the app got it right.
Open "How this answer was made" every time: read the SQL and the rows, not just the sentence.
-->

**App URL:** https://nyc-car-crashes.streamlit.app

**Tables the app uses:** car_crashes, crashes_by_zip_day, crashes_borough_summary, crashes_deaths_top_zips

## The five questions

| # | Kind | Question you asked | What the app said | SQL right? (yes / partly / no) | Verdict (good / weak / wrong) | Why |
|---|---|---|---|---|---|---|
| 1 | From finding 1 | What was the average number of car crashes in Brooklyn in the last month? | In the last month, the average number of car crashes in Brooklyn was 38.5 per day. | Yes | Good | My finding previously was that "Brooklyn had an average of 42.7 car crashes per day in the last month." The numbers are close but a change is expected due to the data refreshing daily. |
| 2 | From finding 2 | How many people have died in NYC from car crashes in the last month? | Based on the recent data, 6 people have died in NYC from car crashes in the last month. | Yes | Good | My finding was that "There have been 6 deaths in NYC due to car crashes in the past 30 days." |
| 3 | From finding 3 | What day in the last month had the most car crashes? | The day with the most car crashes in the last month was November 12, 2026, with a total of 153 crashes. | Yes | Good | My finding previously was that "October 29th had 183 car crashes, the most of any day in the past month." The numbers are close but October 29th is now beyond the 30 day window. |
| 4 | A harder one: needs two tables, a date range, or a comparison | What types of deaths occurred in the ZIP codes with the highest number of fatalities? | This data can't answer that. The tables do not contain a breakdown of the types of deaths (pedestrian, cyclist, motorist) for the top ZIP codes for fatalities; the crashes_deaths_top_zips table only provides total_fatalities. | No | Weak | The app did not show any SQL and did not attempt to utilize more than one table. It previously found the ZIP codes with the most deaths, which it could have then searched for in the car_crashes table. |
| 5 | One your data CAN'T answer: it should say so, not guess | What day in the last year had the most car crashes? | This data can't answer that. The tables only contain data for the last 30 days, so we cannot determine the day with the most car crashes in the last year. | N/A | Good | It did not attempt to query because it knew the data did not reach a year back. |

**Verdict guide**

- **Good:** right number, right table, the sentence matches the rows.
- **Weak:** roughly right, but it used the wrong table, missed a filter, or the sentence overstates what the rows show.
- **Wrong:** wrong number, an error, or it made up an answer to a question the data can't answer.

## One improvement, tested

Pick your weakest answer. Change ONE thing, push, wait for the app to update (about a minute), and ask the same question again.

**Question:** What types of deaths occurred in the ZIP codes with the highest number of fatalities?

**What was wrong:** The app did search for the ZIP codes with most deaths in the clean table. It could have search for the zip code and filtered for deaths > 0, then checked which columns with different categories of deaths were greater than zero.

**What I changed** (tick one and describe it):

- [ ] the data dictionary (`docs/data_dictionary.md`): a clearer meaning, units or allowed values
- [ ] `extra_instructions` in `app.toml`
- [x] a new or changed table in `project.toml`

The types of deaths were added as columns to the "crashes_deaths_top_zips" table. These columns already existed in the clean table, car_crashes.

**Before:** (what it said) This data can't answer that. The tables only store the total number of fatalities (total_fatalities) for the top ZIP codes, but do not provide a breakdown of the types of deaths such as pedestrians, cyclists, or motorists for those specific top ZIP summary records.

**After:** (what it says now) The ZIP codes with the highest number of fatalities—which all recorded 1 total fatality—saw a total of 5 pedestrian fatalities and 1 cyclist fatality. Specifically, pedestrian deaths occurred in ZIP codes 11421, 10026, 11203, 10002, and 11101, while a cyclist death occurred in ZIP code 10011.


## What leaves your control

Every question sends your question, your table descriptions and some result rows to Google's free Gemini tier. In 2–3 sentences: is that acceptable for your data? What would you change before using this app with non-public data?

That is acceptable for my data. For non-public data, I would remove unique IDs or any other personal identifiers. 