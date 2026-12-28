# Task 2: Quarterly User Access Review

## Findings Table (summary)

| Person | System | Problem | What to do |
|---|---|---|---|
| Aarti Deshpande (GCL-0181) | directory | Leaver account still enabled | Disable within 1 working day |
| Aarti Deshpande (GCL-0181) | directory | Post-exit logon 21-11-2026 22:11 IST | Escalate as possible incident |
| Aarti Deshpande (GCL-0181) | vpn | Leaver account still enabled | Disable within 1 working day |
| Aarti Deshpande (GCL-0181) | vpn | Post-exit VPN session 15-11-2026 00:35 IST | Escalate as possible incident |
| Harshad Shaikh (GCL-0182) | directory, finance, vpn | Leaver accounts still enabled in 3 systems | Disable within 1 working day |
| Ashwini Ghorpade (GCL-0138) | booking_console | Leaver account still enabled | Disable within 1 working day |
| Ashwini Ghorpade (GCL-0138) | booking_console | Post-exit login 02-11-2026 10:12 IST | Escalate as possible incident |
| Nikhil Ghorpade (GCL-0028) | booking_console | Leaver account still enabled | Disable within 1 working day |
| Madhuri Gavade (GCL-0037) | vpn | Leaver account still enabled | Disable within 1 working day |
| Pallavi Hiremath (GCL-0049) | booking_console | Leaver account still enabled (Locked = enabled) | Disable within 1 working day |
| Seema Pujari (CTR-04) | directory, booking_console | Expired contractor accounts still enabled | Disable within 1 working day; tell sponsor |
| Kailas Sawant (CTR-12) | vpn | Expired contractor account still enabled | Disable within 1 working day; tell sponsor |
| ACCTSHARED | finance | Shared login in finance — never allowed | Replace with named accounts |
| GCL0999 | finance | Unmatched named account | Disable unless owner found |
| training01@ghatpath.example | booking_console | Unmatched staff account | Disable unless owner found |
| nikhil.more / test.booking | directory | Unmatched accounts | Disable unless owner found |
| r.kulkarni | vpn | Unmatched VPN account | Disable unless owner found |
| relief.counter | booking_console | Unregistered shared account | Register or disable |
| svc-gps-import | directory | Unregistered service account | Register or disable |
| svc-kiosk-sync | directory | Orphaned owner (GCL-0148 is leaver) | Assign new owner |
| Ashwini Jagtap (GCL-0116) | booking_console | Excess role refund_initiator + SoD-3 conflict | Remove extra role |
| Manisha Mane (GCL-0198) | booking_console | Excess role refund_approver + SoD-3 conflict | Remove extra role |
| Ajay Chavan (GCL-0086) | booking_console, vpn | Excess roles (user_admin, admin) | Remove extra roles |
| Kedar Chougule (GCL-0036) | booking_console | Excess roles agent, refund_approver | Remove extra roles |
| GCL-0040 | finance | Whole finance account excess (Depot Supervisor) | Remove all finance roles |
| GCL-0084 | finance | Extra role admin | Remove extra role |
| GCL-0093 | finance | Extra role payment_approver + SoD-1 conflict | Remove extra role |
| GCL-0013 | finance | SoD-2 conflict (vendor_master + payment_approver) | Remove one role or record exception |
| Aarti Bhosale (GCL-0053) | booking_console+finance | SoD-4 conflict | Remove one role or record exception |
| Madhuri Lokhande (GCL-0088) | booking_console+finance | SoD-4 conflict | Remove one role or record exception |
| ... (dormant accounts in findings.csv) | ... | ... | Ask manager to confirm |

**Full list: 50 findings — see `findings.csv` in this repo.**

## Message to IT Team

Hi IT Team,

Quarterly User Access Review ke dauran humein kuch urgent access issues mile hain.

**Most urgent — possible security incident:** Aarti Deshpande (GCL-0181) ka exit 14-11-2026 tha, lekin unke accounts par exit ke baad bhi activity dikhi hai:
- VPN session VS100227 started 15-11-2026 00:35 IST (after exit day 23:59:59 IST)
- Directory logon 21-11-2026 22:11 IST
- VPN session VS100247 on 21-11-2026

Please escalate to the security lead today, disable all of Aarti Deshpande's accounts, and preserve all logs. Do not contact the former employee.

**Second urgent case:** Ashwini Ghorpade (GCL-0138) exited 31-10-2026 but logged into Booking Console on 02-11-2026 10:12 IST — also needs immediate escalation and disabling.

**Also urgent:** several leaver accounts and expired contractor accounts are still enabled across directory, booking_console, finance and vpn systems. Please disable these within 1 working day per policy.

Full findings are in `findings.csv` (50 rows). Please prioritise Critical and High items first.

Thanks!
