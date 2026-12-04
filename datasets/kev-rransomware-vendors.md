# Which three software vendors should a security manager at a mid size company patch first this quarter?

## Who decides what
A security manager decides which three software vendors to patch first this quarter.

## Data
- Publisher: US Cybersecurity and Infrastructure Security Agency (CISA)
- Link: https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- Date accessed: 11/22/2026
- License or terms: CC0 (universal public domain), per the cisagov/kev-data GitHub README. The CISA catalog page itself could not be read, so the license was read only on GitHub.
- Repo rule: LINK ONLY

## What one row means
A company and it's cybersecurity data breaches.

## What I did in my tool (Excel or Tableau)
- Columns I kept: cveID, vendorProject, dateAdded, knownRansomwareCampaignUse, Year (a new column I added with =YEAR on dateAdded)
- Filters: knownRansomwareCampaignUse = Known
- Pivot: rows vendorProject, columns Year, values Count of cveID
- Rows after my filters: 361
- Check pivot: I expected 361 and found 361
- Pivot file: analysis/kev-ransomware-vendors-pivot.csv

## What the numbers show
```
knownRansomwareCampaignUse          Known

Count of cveID              Column Labels
Row Labels                           2026  2025  2024  2023  2022  2021  Grand Total
Accellion                                                             4            4
Adobe                                               2           8     1           11
Apache                                                    2     1     5            8
Array Networks                                      1                              1
Atlassian                                           1     2     2     3            8
BeyondTrust                             1                                          1
BQE                                                                   1            1
Broadcom                                1                                          1
Check Point                             1           1                              2
Cisco                                   2           1     1     2     1            7
Citrix                                        1           2     1     3            7
Cleo                                                2                              2
ConnectWise                             1           1                              2
CrushFTP                                      1                                    1
CyberPersons                                        2                              2
Dasan                                                           1                  1
D-Link                                                          2                  2
dotCMS                                                          1                  1
DotNetNuke (DNN)                                                      1            1
Drupal                                                          1     1            2
Exim                                                                  1            1
F5                                                        1     1     2            4
ForgeRock                                                             1            1
Fortinet                                      3     2     1     5     3           14
Fortra                                        1           1                        2
GIGABYTE                                                        4                  4
GitLab                                                                1            1
IBM                                                       1     1                  2
Intel                                                     1                        1
Ivanti                                        2     5     2           3           12
Jenkins                                             1                              1
JetBrains                               2           1     1                        4
Kaseya                                                          2     1            3
Langflow                                      1                                    1
Laravel                                                   1                        1
Linux                                               2                              2
Meta                                          1                                    1
Microsoft                               4     7    10     6    54    36          117
Mitel                                         2           2     1                  5
Mozilla                                             1                              1
Netwrix                                                   1                        1
NextGen Healthcare                                  1                              1
Nx                                      1                                          1
Oracle                                  1     2           1     9                 13
Palo Alto Networks                      1           3           2                  6
PaperCut                                1                 1                        2
PHP                                                             1                  1
PHP Group                                           1                              1
Progress                                            1     2           1            4
PTC                                     1                                          1
Qlik                                          1           2                        3
QNAP                                                            9                  9
Quest                                                           1                  1
RARLAB                                        1           1     2                  4
Red Hat                                                         3     1            4
Rejetto                                             1                              1
Samba                                                     1                        1
SAP                                           2                       1            3
SimpleHelp                              2     1                                    3
Sitecore                                                        1                  1
SmarterTools                            3                                          3
SolarWinds                              1                             1            2
SonicWall                               2     2     1           3     5           13
Sophos                                        1                       1            2
Synacor                                                         6                  6
SysAid                                                    1                        1
TanStack                                1                                          1
Telerik                                                   1                        1
TerraMaster                                               1                        1
Veeam                                               1     1     2                  4
Veritas                                                   3                        3
VMware                                        1     1           2     5            9
VMware Tanzu                                                    1                  1
WatchGuard                                    1                                    1
Webmin                                                          1                  1
WebPros                                 1                                          1
WebRTC                                                          1                  1
WSO2                                                            1                  1
ZK Framework                                              1                        1
Zoho                                                      1           1            2
Zyxel                                               1     1                        2
Grand Total                            27    31    44    43   132    84          361
```

## My finding
With the data filtered to knownRansomwareCampaignUse= Known, it can be concluded that Microsoft had the highest cybersecurity vulnerabilities in 2022 with 54 known ransomware campaign use.

## What this data cannot show
What was decided and the order or severity of importance for each company. 

## What I checked
I built both pivots myself in Excel and expected 361 rows after the Known filter, and my check pivot found 361. At first the Year column was only filled in for one row, so both pivots showed a blank Year column, and my first check pivot was missing the Known filter and showed 1,790. I filled the Year formula down, added the Known filter to the check pivot and refreshed both. An LLM then tested my finding against the pivot text I pasted, and the number 54 and the comparison for Microsoft in 2022 matched my pivot.

## Number trail
See analysis/number-trail.md
