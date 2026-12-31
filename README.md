# Torodo Cyber Security Task 2 — Completed Access Review

This repository contains the completed review deliverables for the fictional Ghatpath Coach Lines dataset.

## Deliverables
- `findings.csv` — 52 findings, using the required schema.
- `identity_map.csv` — account-to-person mapping.
- `ESCALATION.md` — urgent memo covering post-exit activity.
- `ACCESS-REVIEW-REPORT.md` — review summary, risks, role-matrix issues, data-quality issues, method and limits.
- `review.py` — reproducible Python 3 standard-library review script.
- `kit/` — source data, policy, templates and validation script required to reproduce the review.

## Reproduce
From the repository root, with Python 3.9+:

```bash
python review.py
python kit/tools/check_findings.py findings.csv --kit kit
```

The review script regenerates the findings, identity map, escalation memo and report from the supplied exports and policy.

## Validation output
```text
PASS  file is UTF-8
PASS  header is exactly: finding_id,finding_type,rule_ref,system,account,person_id,evidence,severity,action
PASS  file has finding rows (52)
PASS  every row has 9 columns
PASS  every finding_id looks like F-001
PASS  finding_id values are unique
PASS  finding_type is one of the 9 codes
PASS  rule_ref matches the finding_type
PASS  severity matches the finding_type
PASS  system is one of the allowed names
PASS  SOD-4 rows use system booking_console+finance
PASS  every account exists in the export of that system (exact spelling)
PASS  every person_id exists in hr_roster.csv or contractors.csv
PASS  person_id is filled in where the policy needs it
PASS  no duplicate findings for the same rule and account
PASS  every row has evidence
PASS  every row has an action

Your counts by finding_type (for your report, not a score):
  LEAVER_ENABLED         9
  POST_EXIT_ACTIVITY     3
  CONTRACTOR_EXPIRED     3
  EXCESS_ROLE            12
  DORMANT                11
  UNMATCHED_ACCOUNT      4
  UNREGISTERED_SERVICE   3
  ORPHANED_OWNER         1
  SOD_CONFLICT           6

17 PASS, 0 FAIL
```

## Review notes
- Review date: 30 November 2026.
- Timestamps were compared using IST conversion and last-working-day rules.
- Locked Booking Console accounts were treated as enabled.
- A contractor whose access_end is 30 November 2026 was not treated as expired on the review date.
- Duplicate employee IDs were resolved using the row with the latest join_date.
- Only synthetic task files were reviewed; no live systems or people were accessed or contacted.
