# NYC 311 Service Requests – Power BI Dashboard

A Power BI report for the Mayor of New York City and the NYPD Police Commissioner. It covers what New Yorkers report to 311, where, how fast each agency responds, and what happens when they do.

## Dataset

| Item | Detail |
|---|---|
| Source | NYC Open Data – *311 Service Requests from 2020 to Present* |
| File | `NYPD Analysis.csv` |
| Rows | 56,759 service requests (one row per `Unique Key`) |
| Columns | 44 |
| Period covered | Fri 20 Nov 2026, 8:40 PM to Thu 26 Nov 2026, 2:06 AM (about one week) |
| Agencies | 13 (NYPD, HPD, DSNY, DOT, DEP, DOB, DHS, DOHMH, DPR, TLC, DCWP, EDC, OOS) |

> Despite the file name, the extract covers only one week. Friday 20 and Thursday 26 November (Thanksgiving) are partial days.

## Data model (star schema)

**Grain:** one fact row per service request.

### Fact table: `Fact_NYPD_Table`
It holds every agency's requests. The name is historical; `Fact_ServiceRequests` would be clearer.

| Column | Notes |
|---|---|
| `Unique Key` | Degenerate dimension |
| `Created Date`, `Closed Date`, `Due Date`, `Resolution Action Updated Date` | Full datetimes (en-US locale) |
| `Created Date Key`, `Closed Date Key`, `Due Date Key`, `Resolution Updated Date Key` | Date-only keys used in relationships |
| `Resolution Hours` | Closed − Created, in hours; null if open or negative |
| `Created Hour`, `Time Band` | Hour of day, and late-night / morning / afternoon / evening band |
| Foreign keys | `AgencyKey`, `ProblemKey`, `LocationKey`, `ResolutionKey`, `TransportID`, … |

### Dimensions
| Dimension | Contents |
|---|---|
| `Date` | Calendar (Power Query), with year, month, week, day name, weekend, holiday and day type. Role-playing: one active and three inactive relationships |
| `Agency` | Agency code and name |
| `Problem` | Problem, Problem Detail, Additional Details, plus a derived `Problem Category` |
| `Location` | Address, street, cross streets, zip, city, borough, BBL, latitude/longitude, location type, plus a derived `Location Group` |
| `Precinct` | Community Board, Council District, Police Precinct |
| `Resolution` | Resolution Description, plus derived `Outcome Category` and `Closure Type` |
| `Transport` | Junk dimension: vehicle type, taxi and bridge/highway columns (mostly empty) |
| `Channel`, `Status` | Small lookups |

### Relationships
- `Date[Date]` → `Created Date Key`: **active**
- `Date[Date]` → `Closed Date Key`, `Due Date Key` and `Resolution Updated Date Key`: **inactive** (switch on with `USERELATIONSHIP`)
- All other dimensions → fact table: one-to-many, single direction

## Power Query preparation

1. **Set dates with the en-US locale.** The source format is `MM/DD/YYYY hh:mm:ss AM/PM`, which fails with day/month regional settings.
   ```m
   = Table.TransformColumnTypes(#"Previous Step",
       {{"Created Date", type datetime}, {"Closed Date", type datetime},
        {"Due Date", type datetime}, {"Resolution Action Updated Date", type datetime}}, "en-US")
   ```
2. **Make every kind of "no value" a single null**: `""`, `N/A` and `n/a`, all applied right after Promoted Headers:
   ```m
   = Table.TransformColumns(#"Promoted Headers",
       List.Transform(Table.ColumnNames(#"Promoted Headers"), (c) =>
           {c, each if _ = null or List.Contains({"", "N/A", "n/a"}, Text.Trim(_)) then null else _}))
   ```
3. **Keep identifier columns as Text:** `Incident Zip`, `BBL`, `Council District`, `Bridge Highway Name` (it contains subway lines like `Q`).
4. **Drop redundant columns:** `Facility Type` (all null), `Park Facility Name` (constant), `Agency Name`, `Park Borough`, `Location`, the State Plane X/Y coordinates and `Intersection Street 1/2`.
5. **Add derived columns:** `Resolution Hours`, the date keys, `Created Hour`, `Time Band` and `Taxi Pickup Area` (including JFK and LaGuardia).
6. **Turn off automatic type detection** so types are set explicitly.

## Mapping files

These CSVs are merged in Power Query (Left Outer join):

| File | Key | Adds |
|---|---|---|
| `problem_category_mapping.csv` | `Problem` | `Problem Category` (8 groups: Quality of life, Housing & buildings, Infrastructure, Sanitation, …) |
| `location_type_mapping.csv` | `Location Type` | `Location Group` (98 raw types → 11 groups) |
| `resolution_closure_type_mapping.csv` | `Resolution Description` | `Closure Type` (Action taken, No problem found, Duplicate, No access, Incomplete info, Referred, No resources, Handed off) |

After each merge, replace null with "Other" or "Not recorded", so new values in later extracts still show up.


There are also mix-adjusted indices (`Wait Index`, `No Problem Found Index`, `Channel Wait Index`). Each compares an area's actual rate with the rate expected from its mix of complaint types; 1.00 means typical.


## Key findings (week of 20–26 Nov 2026)

- **Volume:** 56,759 requests, about 8,100 per day. 31% were not closed at the snapshot, and 20.7% were open more than 24 hours.
- **Mix:** quality of life 53% (parking 14.9k, noise 11.5k), housing 30%, infrastructure 7.5%.
- **The Tuesday–Wednesday peak was caused by heat/hot water complaints** (about 3.7× normal), not a weekday pattern.
- **NYPD** handles 46.6% of requests, with a median close time of 1.2 hours. 40% found nothing on arrival and 13% led to a summons.
- **HPD holds 59% of the open backlog** (10,413 requests). 18% of its closures were "no access".
- **Repeat locations:** 3% of addresses generated 29% of requests. Duplicates are concentrated in heating outages at a few buildings.
- **Equity:** after adjusting for complaint mix, boroughs are within ±5% of each other. The gaps are specific: heat complaints wait longer in Queens, and pest and mold complaints wait longer in Manhattan and the Bronx.
- **Homelessness:** 758 encampment complaints, 70% in Manhattan. Only 15% of people reached accepted help.
- **Taxis/FHV:** 619 requests. Manhattan leads by area, and JFK is the biggest single location (12%).

