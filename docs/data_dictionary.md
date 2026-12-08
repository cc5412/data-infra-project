
# Data dictionary · NYC Car Crashes and Manhattan CB3 311 Complaints

## Part 1 · About the project

**Project:** Motor Vehicle Collisions as reported by the NYPD in the last year, by borough and ZIP code, and 311 service requests in Manhattan Community Board 3 (CB3: the Lower East Side, East Village and Chinatown). The two are compared in CB3.

**Sources:** NYC Open Data, Motor Vehicle Collisions - Crashes (dataset h9gi-nx95), https://data.cityofnewyork.us/resource/h9gi-nx95.json
 NYC Open Data, 311 Service Requests from 2010 to Present (dataset erm2-nwe9), https://data.cityofnewyork.us/resource/erm2-nwe9.json

**Refreshed:** Daily at about 6 AM New York time by GitHub Actions. Each run replaces every table with the last 365 days of data, so older days drop off.

**Citywide vs CB3:**
- The crash tables `car_crashes`, `crashes_by_zip_day`, `crashes_borough_summary` and `crashes_deaths_top_zips` cover all of NYC.
- `car_crashes` has a True/False column, `in_cb3`, that marks crashes inside the CB3 boundary (NYC Community District 103). It is worked out by checking each crash's latitude and longitude against the official boundary file.
- Tables starting with `cb3_` use only crashes inside CB3.
- All 311 tables (names starting with `request` or `requests`) are for CB3 only. There is no 311 data for any other part of the city.
- 311 service requests may also be referred to as SR, requests, or complaints.

**Removed on purpose:**
- For the counts of fatalities and injuries, only "number_of_persons_injured, number_of_persons_killed, number_of_pedestrians_killed, number_of_cyclist_killed," and "number_of_motorist_killed" are kept.
- 311 requests are limited to CB3 and to these complaint types and descriptors only (all other 311 complaints are not in the data):

| complaint_type | agency | descriptors included |
|---|---|---|
| Curb Condition | DOT | Broken Curb, Curb Defect-Metal Protruding, Curb Violation |
| Sidewalk Condition | DOT | Broken Sidewalk |
| Noise - Commercial | NYPD | Car/Truck Horn, Car/Truck Music |
| Noise - Vehicle | NYPD | Car/Truck Horn, Car/Truck Music, Engine Idling |
| Traffic | NYPD | Chronic Speeding, Chronic Stoplight Violation, Congestion/Gridlock, Drag Racing |
 
- Crashes with no ZIP code, or with ZIP code "UNSPECIFIED", are left out of the three ZIP-based tables (`crashes_by_zip_day`, `crashes_borough_summary`, `crashes_deaths_top_zips`), because they can't be placed in a ZIP code. They are still in `car_crashes`.
- Only these injury and fatality counts are kept: number_of_persons_injured, number_of_persons_killed, number_of_pedestrians_killed, number_of_cyclist_killed and number_of_motorist_killed.
 
---

## Part 2 · The tables

## Crash tables (all of NYC)
### Table 1: `course.main.car_crashes`

**What it is:** The clean table for car crashes in NYC.

**One row is:** one motor vehicle collision as reported by the NYPD, anywhere in NYC.

**Built from:** raw_crashes

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| crash_date | timestamp | When the crash occurred | New York time; the time of day is always 00:00:00 | 2026-11-15 00:00:00 
| borough | text | Borough the crash occurred in | BRONX, BROOKLYN, MANHATTAN, QUEENS, STATEN ISLAND; can be empty | BRONX |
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
| in_cb3 | boolean | Whether the crash happened inside Manhattan Community Board 3 | TRUE = inside CB3; FALSE = outside CB3; empty = the crash has no coordinates, so it is unknown | TRUE |

### Table 2: `course.main.crashes_by_zip_day`

**What it is:** A trend, for car crashes in NYC.

**One row is:** one zip code on one day (only days with at least one crash)

**Built from:** car_crashes

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| zip_code | text | Zip code | 5 digits | 10467 |
| crash_date |  timestamp | date | Last 180 days | 2026-11-15 00:00:00 |
| crashes | integer | Count of crashes in that zip code that day | Positive whole numbers | 2 |

### Table 3: `course.main.crashes_borough_summary`

**What it is:** Key metrics, for car crashes in NYC.

**One row is:** one borough, over the last 180 days

**Built from:** car_crashes

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| borough | text | Borough |  The five NYC boroughs | BRONX |
| total_crashes | integer | All car crashes in the past 180 days | count | 765 |
| avg_per_day | number | Average number of crashes per day | count per day, 1 decimal | 38.5 |
| pct_of_city | number | This borough's share of all crashes in the city | percent, 0–100; the five percentages add to 100 | 31.4 |
| zip_codes_affected | integer | ZIP codes with at least one crash | count | 25 |

### Table 4: `course.main.crashes_deaths_top_zips`

**What it is:** A ranking, of fatal car crashes in NYC.

**One row is:** one ZIP code (top 10 only)

**Built from:** car_crashes

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| zip_code | text | ZIP code | 5 digits | 10026 |
| borough | text | Borough the ZIP code is in | The five NYC boroughs | QUEENS |
| total_fatalities | number | All deaths from crashes in that ZIP in the past 180 days | count | 1 |
| pedestrian_fatalities | integer | Pedestrians killed in that ZIP | count | 0 |
| cyclist_fatalities | integer | Cyclists killed in that ZIP | count | 1 |
| motorist_fatalities | integer | Motorists killed in that ZIP | count | 1 |
| crashes | integer | Fatal crashes in that ZIP in the past 180 days (crashes with no deaths are not counted here) | count | 1 |

---
## Crash tables (CB3 only)
### Table 5: `course.main.cb3_crashes_by_day`
 
**What it is:** A trend, of car crashes in Manhattan CB3.
 
**One row is:** one day with at least one crash inside CB3 (days with no crashes are not listed)

**Built from:** car_crashes where in_cb3 is TRUE
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| crash_day | date | Date of the crash | Last 180 days | 2026-11-15 |
| crashes | integer | Crashes inside CB3 that day | Positive whole numbers | 6 |
| injuries | integer | Number of people injured in those crashes | 0 or greater | 3 |
| deaths | integer | Number of people killed in those crashes | 0 or greater | 0 |
| pedestrian_fatalities | integer | Number of pedestrians killed in those crashes | 0 or greater | 0 |
 
### Table 6: `course.main.cb3_crashes_by_street`
 
**What it is:** A ranking, car crashes by street in Manhattan CB3.
 
**One row is:** one street name, for crashes inside CB3, sorted by crashes
 
**Built from:** car_crashes where in_cb3 is TRUE
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| on_street_name | text | Street where the crashes occurred | Street name; one row is empty for crashes with no street name | HOUSTON STREET |
| crashes | integer | Number of crashes inside CB3 on that street | count | 14 |
| injuries | integer | Number of people injured in those crashes | 0 or greater | 5 |
| deaths | integer | Number of people killed in those crashes | 0 or greater | 0 |
| pedestrian_fatalities | integer | Number of pedestrians killed in those crashes | 0 or greater | 0 |
 
## 311 tables (CB3 only)
### Table 7: `course.main.requests_311`
 
**What it is:** The clean table for 311 service requests in Manhattan Community Board 3 (CB3) that relate to general traffic and pedestrian safety conditions.
 
**One row is:** one 311 service request in CB3, for the problems (or complaint types) listed in Part 1
 
**Built from:** raw_311
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| unique_key | integer | The city's ID for the service request | unique; never repeated | 65432101 |
| created_date | timestamp | When the request was made. This is when the person reported the problem, not when the problem happened | New York time | 2026-11-15 14:32:00 |
| closed_date | timestamp | When the city closed the request | Can be empty if the request is still open | 2026-11-20 09:10:00 |
| agency | text | City agency responsible for handling the request | DOT, NYPD | NYPD |
| complaint_type | text | The problem - Main category of the complaint | Curb Condition, Sidewalk Condition, Noise - Commercial, Noise - Vehicle, Traffic | Traffic |
| descriptor | text | Problem detail - More specific details about the problem within the complaint type | Broken Curb, Curb Defect-Metal Protruding, Curb Violation,  Broken Sidewalk, Car/Truck Horn, Car/Truck Music, Engine Idling, Chronic Speeding, Chronic Stoplight Violation, Congestion/Gridlock, Drag Racing     | Chronic Speeding |
| incident_zip | text | ZIP code of the complaint | 5 digits; can be empty | 10002 |
| latitude | number | Latitude of the complaint location | Decimal degrees; can be empty | 40.7185 |
| longitude | number | Longitude of the complaint location | Decimal degrees; can be empty | -73.9870 |
| status | text | Where the request stands | For example: Closed or Open | Closed |
 
### Table 8: `course.main.request_by_type_day`
 
**What it is:** A trend, of 311 SR in CB3.
 
**One row is:** one complaint type on one day (only combinations with at least one request)
 
**Built from:** requests_311
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| complaint_date | date | Day the requests were made | Last 180 days | 2026-11-15 |
| complaint_type | text | Complaint type | Curb Condition, Sidewalk Condition, Noise - Commercial, Noise - Vehicle, Traffic | Noise - Vehicle |
| service_requests | integer | Number of requests of that type that day | positive whole numbers | 4 |
 
### Table 9: `course.main.request_detail_summary`
 
**What it is:** Key metrics, of 311 SR in CB3.
 
**One row is:** one agency, complaint type and descriptor combination, over the last 180 days
 
**Built from:** requests_311
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| agency | text | City agency responsible for handling the request | DOT, NYPD | NYPD |
| complaint_type | text | Main category of the complaint | Curb Condition, Sidewalk Condition, Noise - Commercial, Noise - Vehicle, Traffic | Traffic |
| descriptor | text |  Specific problem detail | Broken Curb, Curb Defect-Metal Protruding, Curb Violation,  Broken Sidewalk, Car/Truck Horn, Car/Truck Music, Engine Idling, Chronic Speeding, Chronic Stoplight Violation, Congestion/Gridlock, Drag Racing | Chronic Speeding |
| service_requests | integer | Total requests in the last 180 days | count | 22 |
| avg_per_day | number | Requests divided by the number of days that had at least one such request. It is NOT divided by 180, so it is higher than the true daily average for rare problems | count per day, 1 decimal | 1.4 |
| pct_of_problems | number | Share of all requests in this table | percent, 0–100; all rows add to 100 | 7.9 |
| days_affected | integer | Days with at least one such request | count, at most 180 | 16 |
 
### Table 10: `course.main.requests_top_days`
 
**What it is:** A ranking, of 311 SR in CB3.
 
**One row is:** one day (top 10 days only), ranked by number of requests
 
**Built from:** requests_311
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| complaint_date | date | Day the requests were made | Last 180 days | 2026-11-12 |
| total_service_requests | integer | All requests that day, all complaint types | count | 31 |
 
## Joined tables: CB3 crashes and 311 service requests
### Table 11: `course.main.cb3_daily_crash_vs_311`
 
**What it is:** A trend chart that joins crashes and complaints
 
**One row is:** one day of crash data and 311 requests. Days with no crashes or no complaints are included and show 0.
 
**Built from:** cb3_crashes_by_day and requests_311
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| day | date | The date | Dates that both datasets cover; ends at the older of the two datasets' latest dates | 2026-11-15 |
| weekday | text | Day of the week | Monday through Sunday | Sunday |
| crashes | integer | Number of crashes inside CB3 that day | 0 or greater | 6 |
| injuries | integer | Number of people injured in those crashes | 0 or greater | 3 |
| deaths | integer | Number of people killed in those crashes | 0 or greater | 0 |
| chronic_speeding_requests | integer | 311 requests with descriptor Chronic Speeding made that day | 0 or greater | 1 |
| chronic_stoplight_requests | integer | 311 requests with descriptor Chronic Stoplight Violation made that day | 0 or greater | 0 |
 
### Table 12: `course.main.cb3_crash_311_correlation`
 
**What it is:** Key metrics. It tests whether CB3 crashes move together with chronic speeding and chronic stoplight complaints.
 
**One row is:** one descriptor compared one way (6 rows)
 
**Built from:** cb3_daily_crash_vs_311
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| descriptor | text | The complaint descriptor compared with crashes | Chronic Speeding, Chronic Stoplight Violation | Chronic Speeding |
| comparison | text | How the days were lined up | "same day" = crashes and complaints on the same day; "complaints the day after crashes" = complaints on the day after each crash day; "7-day rolling totals" = crashes and complaints each added up over 7 days | same day |
| days_compared | integer | Number of days used in the calculation | count; a small number means a weak result | 29 |
| correlation | number | Correlation coefficient | -1 to 1, 2 decimals. 0 means no link; closer to 1 means they rise and fall together; closer to -1 means one rises when the other falls. Empty if one series never changed | 0.12 |
 
### Table 13: `course.main.cb3_complaint_crash_proximity`
 
**What it is:** A table that joins complaints to crashes by location
 
**One row is:** one 311 request with descriptor Chronic Speeding or Chronic Stoplight Violation that has a location, sorted by crashes nearby
 
**Built from:** requests_311 and car_crashes where in_cb3 is TRUE
 
| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| unique_key | integer | The city's ID for the 311 request | unique | 65432101 |
| complaint_day | date | Day the request was made | Last 180 days | 2026-11-15 |
| descriptor | text | Problem, or type of complaint | Chronic Speeding, Chronic Stoplight Violation | Chronic Speeding |
| latitude | number | Latitude of the complaint location | Decimal degrees | 40.7185 |
| longitude | number | Longitude of the complaint location | Decimal degrees | -73.9870 |
| crashes_within_50m | integer | CB3 crashes within about 50 meters of the complaint location. Counts every crash in the 180-day window, whether before or after the complaint | 0 or greater | 3 |
| injuries_within_50m | integer | Number of people injured in those crashes | 0 or greater | 2 |
| deaths_within_50m | integer | Number of people killed in those crashes | 0 or greater | 0 |

## Part 3 · What this data can't tell you

1. It can't show data from previous months or years because it only shows the last 180 days.
2. A crash is a report for a collision where someone is injured or killed, or where there is at least $1,000 worth of damage. Any crash without injury or death or with damage worth less than $1,000 could potentially not be reported.
3. Counts aren't adjusted for cars on the road, locations of highways, or zip code area sizes, so bigger areas with more traffic might have more crashes.
4.  Crashes are added to the city's data with a delay, so the newest days can look lower than they really are.
5. CB3 crash tables leave out crashes with no latitude and longitude, because they can't be placed inside or outside CB3. The CB3 count is therefore a minimum.
6. 311 data covers CB3 only, and only the complaint types listed in Part 1. It says nothing about the rest of the city or about other kinds of 311 complaints.
7. A 311 request date is when someone reported a problem, not when it happened. "Chronic" complaints describe problems that happen again and again, so the date can't be matched to a specific event.
8. Crashes and complaints counted on the same day or near the same place may be linked or may not be. A correlation does not show that one causes the other. With about 180 days of data, correlations are rough, and small numbers of complaints make them unstable.
9. The 50 meter distance in `cb3_complaint_crash_proximity` is an approximation, and the table does not compare against places with no complaints.

## Part 4 · Example questions it can answer

2. How many people have died in NYC from car crashes in the last month? (car_crashes)
3. Which ten ZIP codes had the highest number of fatalities? (crashes_deaths_top_zips)
6. Which streets in CB3 had the most crashes and injuries? (cb3_crashes_by_street)
6. What are the most common 311 complaints in CB3? (request_detail_summary)
7. Do CB3 crashes and chronic speeding complaints happen on the same days? (cb3_daily_crash_vs_311, cb3_crash_311_correlation)
8. Where are the chronic speeding and stoplight complaints in CB3 near the most crashes? (cb3_complaint_crash_proximity) 
