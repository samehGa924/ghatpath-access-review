# Q3 2026-27 User Access Review — Ghatpath Coach Lines (fictional)

Prepared by: Junior Security Reviewer · Date: 30 November 2026 · Review date: 30 November 2026

## 1. Summary

Reviewed 261 accounts across directory, Booking Console, Finance and VPN against the written access standard. Raised 52 findings: 3 Critical, 22 High, 16 Medium and 11 Low. The security lead must act today on all post-exit activity findings: disable affected users’ accounts and preserve logs.

## 2. Findings by type and system

| finding_type | directory | booking_console | finance | vpn | booking_console+finance | Total |
|---|---:|---:|---:|---:|---:|---:|
| POST_EXIT_ACTIVITY | 1 | 1 | 0 | 1 | 0 | 3 |
| LEAVER_ENABLED | 2 | 3 | 1 | 3 | 0 | 9 |
| CONTRACTOR_EXPIRED | 1 | 1 | 0 | 1 | 0 | 3 |
| EXCESS_ROLE | 0 | 4 | 7 | 1 | 0 | 12 |
| DORMANT | 6 | 2 | 1 | 2 | 0 | 11 |
| UNMATCHED_ACCOUNT | 1 | 1 | 1 | 1 | 0 | 4 |
| UNREGISTERED_SERVICE | 1 | 1 | 1 | 0 | 0 | 3 |
| ORPHANED_OWNER | 1 | 0 | 0 | 0 | 0 | 1 |
| SOD_CONFLICT | 0 | 2 | 2 | 0 | 2 | 6 |
| **Total** | 13 | 15 | 13 | 9 | 2 | **52** |

## 3. Top three risks

1. **Post-exit activity (Critical):** account activity after an employee/contractor’s final permitted day may indicate retained credentials or misuse. Escalate today, disable affected users’ accounts, and preserve logs.
2. **Leaver/expired access (High):** enabled accounts after employment or contractor access has ended create avoidable access paths. Disable promptly and confirm all connected systems are covered.
3. **Segregation-of-duties conflicts (High):** a single identity may hold combinations that permit initiating and approving payments/refunds. Remove one role or document a signed exception with a compensating control.

## 4. Problems in the role matrix itself

The role matrix directly permits two prohibited combinations: Finance Manager can receive both vendor_master and payment_approver (SOD-2), and Refunds Officer can receive booking refund_approver plus finance payment_creator (SOD-4). These are design-level conflicts, not merely isolated admin mistakes.

Recommended change: encode incompatible-role constraints in the role matrix/governance process. Prevent assignment of conflicting pairs and require documented, time-bound exceptions with compensating controls.

## 5. Problems in the data

- `hr/hr_roster.csv`: `join_date` mixes `01-03-2015` (DD-MM-YYYY) and `2021-05-08` (YYYY-MM-DD).
- `exports/booking_console_users.csv`: `last_login_ist` uses day/month/year (example `07/11/2026 18:50`), unlike UTC timestamps elsewhere.
- `exports/directory_accounts.csv`: `created_utc` and `last_logon_utc` use UTC with a `Z` suffix, requiring conversion to IST before comparing with HR dates.
- `exports/finance_users.csv`: `last_login` uses a text suffix `UTC` (example `2026-11-12 09:57:01 UTC`).
- `exports/booking_console_users.csv`: legacy `@ghatpathcoaches.example` addresses coexist with `@ghatpath.example`.
- `hr/hr_roster.csv`: duplicate employee_id rows exist; the row with the latest join_date was selected as current.

## 6. Method

Used Python 3 standard library to parse CSV exports, select current HR records, normalize names and legacy email aliases, convert timestamps to IST, map accounts in policy-prescribed order, and apply AR-1–AR-8 and SOD-1–SOD-4 with precedence. Identity-map totals: 261 accounts; 243 matched to a person; 10 unmatched person accounts.

Repeat with `python review.py`, then run `python kit/tools/check_findings.py findings.csv --kit kit`.

## 7. Limits

This is a point-in-time review of supplied synthetic exports only. It does not prove whether credentials were used by the named person, whether activity was malicious, whether every system account was exported, or whether access was actually removed. No live login, scanning, or contact with the fictional company was performed. Obtain complete audit logs, account-owner attestations, role-change approvals, service-account evidence, and a verified joiner/mover/leaver feed for a full assurance review.
