# What kind of ownership is preferred?

## Who decides what
A group of doctors are opening up a new facility and deciding on what type of partnership gets the best rates. They are taking all factors into consideration.
## Data
- Publisher: Centers for Medicare & Medicaid Services (CMS)
- Link: https://data.cms.gov/provider-data/dataset/xubh-q36u
- Date accessed: 11/22/2026
- License or terms: No license or terms statement was found on the CMS page, so the terms are not confirmed.
- Repo rule: LINK ONLY

## What one row means
Each row represents a different hospital facility and all the major characteristics like location and rating.

## What I did in my tool (Excel or Tableau)
- Columns I kept: Facility ID, Facility Name, State, Hospital Type, Hospital Ownership, Hospital overall rating
- Filters: In Excel I removed every hospital whose Hospital overall rating was "Not Available", so only hospitals with a rating from 1 to 5 stay.
- Pivot: rows Hospital Ownership, columns none, values Average of Hospital overall rating and Count of Facility Name
- Rows after my filters: 3,166
- Check pivot: I expected 3,166 and found 3,166
- Pivot file: analysis/hospital-star-ratings-pivot.csv

## What the numbers show
```
Row Labels                                    Average of Hospital overall rating   Count of Facility Name
Government - Federal                          2.916666667                          12
Government - Hospital District or Authority   2.92139738                           229
Government - Local                            2.926553672                          177
Government - State                            2.868421053                          38
Physician                                     3.5                                  18
Proprietary                                   2.787148594                          498
Tribal                                        4.333333333                          3
Veterans Health Administration                4.160714286                          112
Voluntary non-profit - Church                 3.37037037                           216
Voluntary non-profit - Other                  3.304166667                          240
Voluntary non-profit - Private                3.310536044                          1623
Grand Total                                   3.207517372                          3166
```

## My finding
After filtering out the hospitals where the rating wasn't available,  tribal ownership has the highest average rating at 4.33 in 2026.

## What this data cannot show
It doesn't show how populated the facilities are to be receiving those ratings.

## What I checked
I needed to add the count of facility name because I initially had another factor included in the pivot table. The LLM was able to flag that it was incorrect and when it was completed successfully.

## Number trail
See analysis/number-trail.md
