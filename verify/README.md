# Verification (verify/)

`verify_people.py` re-checks every person in the list against public pages. It never guesses emails and never sends email.

Run it from the repo root after new daily rows land:

```
python3 verify/verify_people.py --repo . --profile bay_fc
```

Only rows not already in `verify/bay_fc_verification.csv` are fetched, so a daily rerun checks just the new rows. `--recheck` redoes everything; `--recheck-status unverifiable` redoes one status.

## Columns added to each list CSV
| column | meaning |
|---|---|
| verify_status | `verified`: name found today on the row's network page (Sand Hill Angels), own or firm site, or a site listed on the profile, and the row's LinkedIn is linked from that page. `listed_only`: name found only on a directory (superscout). `unverifiable`: the only source is a LinkedIn profile (which can't be fetched), the page is unreachable, the name is not on it, or the row's LinkedIn or verified email is not on that page |
| verify_detail | what was checked and what was found, including whether the email is printed on its source page and whether its domain has MX records |
| verify_source_url | the page the check used |
| verified_at | date of the check |
| email_deliverability | ZeroBounce result for the address (paid, about 2 cents per email; blank if not run) |

## Dec 4, 2026 run (875 people)
- verified: 139 (116 on the Sand Hill Angels page, 23 on their own, firm or listed site)
- unverifiable: 736
  - 578 have no source but a LinkedIn profile, which can't be fetched. These need a people-data lookup to confirm.
  - 64 cite the superscout Midas list, which refuses automated fetches (403).
  - 94 others: page unreachable, name not on the page, or LinkedIn not linked from the page.
- corrected: 0.
- emails: 112 on the list. 43 are printed on their source page today, 29 are not, and 40 could not be checked (no readable source page). Of 23 marked own or firm site, 19 are printed there today. No domain lacks a mail server. No ZeroBounce run yet.
