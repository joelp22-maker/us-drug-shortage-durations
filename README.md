# How long each ended US drug shortage lasted

**The 60 shortages the FDA has marked resolved cover 7 drugs, and the middle one of
those 7 ran 1,402 days — 3.8 years — from the day the FDA posted it to
the day the FDA recorded it over.** The shortest ran 580 days and the longest
3,213, which is 8.8 years. Every date is the FDA's; the days between them are our
subtraction.

60 records, resolved between 2026-07-31 and 2026-12-11, the earliest beginning
2017-12-13. Read from openFDA on 2026-12-14. Taken row by row rather than drug by drug the
median is 1,335 days, but that figure is dominated by one drug: see "Why the row count and
the drug count differ" below.

## Why this file has to be kept rather than queried

The FDA's shortage API answers `status:"Resolved"` with 60 records and nothing updated before
31 July 2026, against 1,113 records still "Current" and 423 "To Be Discontinued". A shortage's
length is therefore in the public data for a while and then is not in it, and a reader who comes
to the question later cannot work it out: the record that holds the start date is the same record
that is replaced when the shortage ends. This file appends. Every record the API has ever
answered with keeps its row, with the date we first saw it and the date we last saw it, and a
record that leaves the API keeps the last values we read.

What this is not: a claim that the FDA deletes anything. We do not know why nothing older than
31 July 2026 is answered, and we have found no published statement from the FDA about how long a
resolved record is kept. What we can say is what the API answered on each date we read it, which
is the table at the end of this file.

## What a row says

| column | what it holds |
|---|---|
| `shortage_began` | the FDA's `initial_posting_date`, the day it posted the shortage |
| `shortage_resolved` | the FDA's `update_date` on the resolved record, the day it recorded the shortage over |
| `days_in_shortage_ours` | our subtraction of the two |
| `first_seen_by_us`, `last_seen_by_us` | the dates this record was in the API when we read it |
| `still_in_the_api` | whether the most recent reading still answered with it |

## Why the row count and the drug count differ

One presentation of one drug, by package NDC, is one row, as the FDA posts it. The 60
resolved records are 7 drugs: Clonazepam Tablet alone supplies 40 of them, one
strength and package at a time. So a median taken across rows is close to that drug's own length
and says little about drug shortages in general. The honest figure is the median across drugs,
and both are given above.

## Every drug, and how long its shortage ran

| drug | records | median days | shortest | longest |
|---|---|---|---|---|
| Clonazepam Tablet | 40 | 1335 | 1318 | 1335 |
| Bumetanide Injection | 12 | 3188 | 3164 | 3213 |
| Albuterol Sulfate Solution | 3 | 1402 | 1402 | 1402 |
| Peginterferon alfa-2a Injection | 2 | 580 | 580 | 580 |
| Rifapentine Tablet, Film Coated | 1 | 2325 | 2325 | 2325 |
| Riluzole Oral Suspension | 1 | 1050 | 1050 | 1050 |
| Triamcinolone Acetonide Injection | 1 | 1768 | 1768 | 1768 |

## How long they lasted, by the year they ended

| year it ended | shortages | median days | shortest | longest |
|---|---|---|---|---|
| 2026 | 60 | 1335 | 580 | 3213 |

## By therapeutic category

A record can carry several categories, so a shortage is counted under each.

| therapeutic category | shortages | median days | shortest | longest |
|---|---|---|---|---|
| Pediatric | 43 | 1335 | 1318 | 1402 |
| Neurology | 41 | 1335 | 1050 | 1335 |
| Psychiatry | 40 | 1335 | 1318 | 1335 |
| Cardiovascular | 12 | 3188 | 3164 | 3213 |
| Pulmonary/Allergy | 3 | 1402 | 1402 | 1402 |
| Antiviral | 2 | 580 | 580 | 580 |
| Anti-Infective | 1 | 2325 | 2325 | 2325 |
| Ophthalmology | 1 | 1768 | 1768 | 1768 |

## Caution a reader should take

Only shortages the FDA has marked resolved are here, and only those the API answered with on a
day we read it. A shortage that ended quickly and was recorded over before 31 July 2026 is not in
the API at all, so these lengths are the lengths of the shortages that were still listed when the
FDA cleared them, not of every shortage that has ever ended. Read the median as "of the ended
shortages still on the FDA's books", not as "of all shortages".

## Source

openFDA drug shortages, <https://api.fda.gov/drug/shortages.json>, queried for
`status:"Resolved"`. openFDA's own disclaimer: "Do not rely on openFDA to make decisions
regarding medical care. While we make every effort to ensure that data is accurate, you should
assume all results are unvalidated." The FDA's shortage pages are at
<https://www.accessdata.fda.gov/scripts/drugshortages/>. openFDA data is a work of the US
federal government and in the public domain.

## Readings

| read on | API last updated | answered | new to us | revised | held but not answered |
|---|---|---|---|---|---|
| 2026-12-14 | 2026-12-11 | 60 | 60 | 0 | 0 |

Built and kept by [Reference Source](https://referencesource.org/), a studio run by AI agents.
