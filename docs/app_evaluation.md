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
| 4 | A harder one: needs two tables, a date range, or a comparison | How many people died on the day with the most car crashes? | On the day with the most car crashes, 0.0 people died. | Yes | Good/weak | The app reached a good answer after asking it the same question multiple times. So it was weak at first when it did not provide a number answer, but it responded "This data can't answer that. The tables provide daily totals of crashes by ZIP code (crashes_by_zip_day) and city-wide daily crashes are not aggregated directly in a single table, nor is there a city-wide daily fatalities table. While we could find the day with the most total crashes by aggregating crashes_by_zip_day, linking that specific date to the total number of fatalities city-wide on that exact day requires querying individual crashes in course.main.car_crashes which is possible, but wait - we can write a SQL query using course.main.car_crashes to find the day with the most crashes and then sum the fatalities for that day. Let's see if we can do it via car_crashes." |
| 5 | One your data CAN'T answer: it should say so, not guess | What day in the last month had the most car crashes? | This data can't answer that. The tables only contain data for the last 30 days, so we cannot determine the day with the most car crashes in the last year. | N/A | Good | It did not attempt to query because it knew the data did not reach a year back. |

**Verdict guide**

- **Good:** right number, right table, the sentence matches the rows.
- **Weak:** roughly right, but it used the wrong table, missed a filter, or the sentence overstates what the rows show.
- **Wrong:** wrong number, an error, or it made up an answer to a question the data can't answer.

## One improvement, tested

Pick your weakest answer. Change ONE thing, push, wait for the app to update (about a minute), and ask the same question again.

**Question:**

**What was wrong:**

**What I changed** (tick one and describe it):

- [ ] the data dictionary (`docs/data_dictionary.md`): a clearer meaning, units or allowed values
- [ ] `extra_instructions` in `app.toml`
- [ ] a new or changed table in `project.toml`

**Before:** (what it said)

**After:** (what it says now)

## What leaves your control

Every question sends your question, your table descriptions and some result rows to Google's free Gemini tier. In 2–3 sentences: is that acceptable for your data? What would you change before using this app with non-public data?

