# Data dictionary · NYC Car Crashes

## Part 1 · About the project

**Project:** Motor Vehicle Collisions as reported by the NYPD in the last 30 days, by borough and ZIP code.

**Source:** NYC Open Data, Motor Vehicle Collisions - Crashes (dataset h9gi-nx95), https://data.cityofnewyork.us/resource/h9gi-nx95.json

**Refreshed:** Daily at about 6 AM New York time by GitHub Actions. Each run replaces every table with the last 30 days of crashes, so older days drop off.

**Removed on purpose:** Crashes with zip code "UNSPECIFIED", because they can't be placed in a zip code. For the counts of fatalities and injuries, only "number_of_persons_injured, number_of_persons_killed, number_of_pedestrians_killed, number_of_cyclist_killed," and "number_of_motorist_killed" are kept.

---

## Part 2 · The tables

### Table 1: `course.main.car_crashes`

**What it is:** The clean table

**One row is:** one motor vehicle collision as reported by the NYPD.

**Built from:** raw

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| crash_date | timestamp | When the crash occurred | New York time | 2026-11-15 00:00:00 
| borough | text | Borough the crash occurred in | BRONX, BROOKLYN, MANHATTAN, QUEENS, STATEN ISLAND | BRONX |
| zip_code | text | ZIP code the crash occurred in | 5 digits; can be empty | 10467 |
| latitude | number | Latitude of the crash location | Decimal degrees; can be empty | 40.844975 |
| longitude | number | Longitude of the crash location | Decimal degrees; can be empty | -73.902466 |
| on_street_name | text | Street where the crash occurred | Street name; can be empty | WEBSTER AVE |
| number_of_persons_injured | integer | Total number of persons injured in the collision | 0 or greater | 2 |
| number_of_persons_killed | integer | Total number of persons killed in the collision | 0 or greater | 1 |
| number_of_pedestrians_killed | integer | Number of pedestrians killed in the collision | 0 or greater | 0 |
| number_of_cyclist_killed | integer | Number of cyclists killed in the collision | 0 or greater | 1 |
| number_of_motorist_killed | integer | Number of motorists killed in the collision | 0 or greater | 0 |
| collision_id | text | NYPD's ID for the collision report | unique; never repeated | 657844ebf7259194a1db52d09d4b8d31 |

### Table 2: `course.main.crashes_by_zip_day`

**What it is:** A trend

**One row is:** one zip code on one day

**Built from:** car_crashes

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| zip_code | text | Zip code | 5 digits | 10467 |
| crash_date |  timestamp | date | last 30 days | 2026-11-15 00:00:00 |
| crashes | integer | Count of crashes in that zip code that day | 0 or positive whole numbers | 2 |

### Table 3: `course.main.crashes_borough_summary`

**What it is:** Key metrics

**One row is:** one borough, over the last 30 days

**Built from:** car_crashes

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| borough | text | Borough | the five boroughs | BRONX |
| total_crashes | integer | All car crashes in the past 30 days | count | 765 |
| avg_per_day | number | Average number of crashes per day | count per day, 1 decimal | 38.5 |
| pct_of_city | number | This borough's share of all crashes in the city | percent, 0–100; the five add to 100 | 31.4 |
| zip_codes_affected | integer | ZIP codes with at least one crash | count | 25 |

### Table 4: `course.main.crashes_deaths_top_zips`

**What it is:** A ranking

**One row is:** one ZIP code (top 10 only)

**Built from:** car_crashes

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| zip_code | text | ZIP code | 5 digits | 10026 |
| borough | text | Borough the ZIP code is in | the five boroughs | QUEENS |
| total_fatalities | number | All deaths from crashes in that ZIP in the past 30 days | count | 1 |
| number_of_pedestrians_killed | integer | Number of pedestrians killed in the collision | 0 or greater | 0 |
| number_of_cyclist_killed | integer | Number of cyclists killed in the collision | 0 or greater | 1 |
| number_of_motorist_killed | integer | Number of motorists killed in the collision | 0 or greater | 0 |
| crashes | integer | Car crashes in that ZIP in the last 30 days | count | 1 |

---

## Part 3 · What this data can't tell you

1. Only the last 30 days. It can't show data from previous months or years.
2. A crash is a report for a collillion where someone is injured or killed, or where there is at least $1000 worth of damage. Any crash without injury or death or with damage worth less than $1000 could potentially not be reported.
3. Counts aren't adjusted for cars on the road, locations of highways, or zip code area sizes, so bigger areas with more traffic might have more crashes.

## Part 4 · Example questions it can answer

1. What was the average number of car crashes in Brooklyn in the last month? (crashes_borough_summary)
2. How many people have died in NYC from car crashes in the last month? (car_crashes)
3. Which ten ZIP codes had the highest number of fatalities? (crashes_deaths_top_zips)
4. What day in the last month had the most car crashes? (crashes_by_zip_day)
