# BuildMate Rentals: an end-to-end data pipeline on Microsoft Fabric

BuildMate rents out heavy machines, such as cranes and excavators, from six depots around Pune. Its data sits in four systems that don't talk to each other, so nobody could answer simple questions like "how much does each depot earn?" or "how many machines are out right now?"

This project takes the raw files from all four systems, cleans them, and builds a star schema and a Power BI report on one platform.

![Report](powerbi_report/report_page.png)

## What the data shows (June 2026)

| Question | Answer |
|---|---|
| Which depot earns the most? | Hadapsar, about ₹1.08 crore |
| Which depot earns the most per rental? | Talegaon, about ₹91,000, nearly double Hadapsar |
| Which depot is the busiest? | Talegaon, with 83.8% of its fleet time in use |
| How many rentals are still out on site? | 175, led by Chakan (45) and Hadapsar (40) |
| Which machines are out the longest? | Loaders, 5.24 days on average |
| What share of rentals is priority? | 27.7% |

**Two things for the business to check**

- The 175 open rentals cover only 120 different machines, so some returns were probably never recorded.
- 8 bills, worth about ₹4.9 lakh, point to rentals that are not in the rental system.

## How it works

```
Raw CSV files  ->  Bronze  ->  Silver  ->  Gold  ->  Semantic model  ->  Power BI report
(34 files)         as it       cleaned     star      (Direct Lake)
                   arrived                 schema
```

| Notebook | What it does |
|---|---|
| `00_Setup_Load_Raw_Data` | Unzips the raw files and looks at the problems in each source |
| `01_Bronze_Ingest` | Loads every file as text, and records the load time and source file for each row |
| `02_Silver_Clean` | Removes duplicates, fixes spellings, dates and amounts, and sets bad rows aside |
| `03_Gold_Star_Schema` | Builds three dimensions and two facts, then runs OPTIMIZE |
| `04_Business_Answers` | Answers six business questions in SQL |

### Row counts

| Data | Bronze | Silver | Set aside | Gold |
|---|---|---|---|---|
| Customers | 602 | 600 | - | 600 |
| Depots | 6 | 6 | - | 6 |
| Rentals | 976 | 942 | 3 | 942 |
| Billing | 787 | 779 | 8 | 779 |

The Gold layer also has a date table with 30 rows, one for each day in June.

![Semantic model](powerbi_report/semantic_model.png)

## Decisions that mattered

**Keeping the machines that are still out.** A rental is bad if the machine came back before it left. Comparing a blank return date gives null, so a plain `filter(~bad)` drops those rows without any error. That would have deleted 175 live rentals, and the report would have shown zero machines out.

```python
bad = F.col("checkin_ts") < F.col("checkout_ts")

rentals.filter(~bad)                              # 767 rows: loses every machine still out
rentals.filter(~F.coalesce(bad, F.lit(False)))    # 942 rows: correct
```

**Reading two date formats.** Registration dates arrive as `21-06-2023` and `2024/10/09` in the same column. Reading only one format would have turned 273 of 600 dates into nulls, with no error.

**Keeping Bronze as text.** If Spark guessed the types, a value it couldn't read could be lost before anyone saw it. Types are set in Silver, where failures are counted.

**Left join for billing.** An inner join would have dropped the 8 unmatched bills without a warning. They are saved in a side table instead.

**No partitioning.** The largest table has fewer than 1,000 rows, so partitioning would only create many tiny files.

**Safe to run again.** Every table is rebuilt with `overwrite`, and rentals keep one row per `rental_id`. Running the notebooks twice gives the same counts, and a new daily file adds only its own rentals.

## A note on shared capacity

Fabric notebooks, reports and pipelines all share one paid capacity. One heavy job can slow down or block everything else. On the small F2 capacity used here, a second notebook could not start until the first session was stopped. I would watch the Monitor page for running sessions, stop sessions after use, schedule heavy jobs away from report hours, and pause the capacity when it isn't needed.

## In production, I would add

- An error table for dates and values that can't be read, with the original text and a reason
- A short report to the source teams listing the values that match no rule
- A schedule that runs the notebooks in order each day

## Tools

Microsoft Fabric (Lakehouse, Spark notebooks, Direct Lake), PySpark, Spark SQL, Delta Lake, Power BI, DAX
