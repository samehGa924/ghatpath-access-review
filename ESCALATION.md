# Security Escalation Memo — Post-exit Activity

**To:** Security Lead, Ghatpath Coach Lines (fictional)  
**Date:** 30 November 2026  
**Classification:** Urgent / Critical

## Summary

The access review identified 3 post-exit activity findings. Treat these as possible security incidents and escalate today. The review used exported records only; no live systems were accessed.

### GCL-0138 — booking_console / `ashwini.ghorpade@ghatpath.example`
GCL-0138 access ended after 2026-10-31 23:59:59 IST; last login 2026-11-02 10:12:00 IST.

### GCL-0181 — directory / `aarti.deshpande`
GCL-0181 access ended after 2026-11-14 23:59:59 IST; last logon 2026-11-21 22:11:07 IST.

### GCL-0181 — vpn / `aarti.deshpande`
GCL-0181 access ended after 2026-11-14 23:59:59 IST; VPN session VS100227 started 2026-11-15 00:35:33 IST from 192.0.2.201; bytes in 2118004, bytes out 389551210; VPN session VS100247 started 2026-11-21 22:10:12 IST from 192.0.2.201; bytes in 1004877, bytes out 612904335.

## Immediate actions
- Disable all accounts belonging to each affected person, including accounts not showing post-exit activity.
- Preserve relevant authentication, application, VPN, and administrative logs; maintain timestamps and chain of custody.
- Do not contact the former employee.
- Escalate to the incident response lead and investigate whether activity was legitimate service use, credential misuse, or another cause. Do not infer motive from these exports.
