# Number trail

Every number in my findings has a row here. Years and dates do not need a row.

| Page | Number or range | Dataset | Filter | Pivot rows / columns / values | Where in your tool (sheet and cell, or Tableau worksheet) |
|---|---|---|---|---|---|
| datasets/hospital-star-ratings.md | 4.33 | CMS Hospital General Information | Hospital overall rating 1 to 5 only, Not Available removed | rows Hospital Ownership, values Average of Hospital overall rating | sheet Pivot, cell B10 (value 4.333333333, rounded to 4.33 on the page) |
| datasets/kev-ransomware-vendors.md | 54 | CISA Known Exploited Vulnerabilities Catalog | knownRansomwareCampaignUse = Known | rows vendorProject, columns Year, values Count of cveID | sheet Pivot, cell F42 |
| datasets/chicago-food-inspections.md | 100% | City of Chicago Food Inspections | inspection_type Canvass and License only; results Pass, Pass w/ Conditions and Fail only | rows facility_type, columns results, values Percent of inspection_id (% of Row Total) | sheet Pivot - Percent, cell C105 |
