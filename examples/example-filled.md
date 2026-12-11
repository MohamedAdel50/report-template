# Daily IT Operations Report

> **Example only.** Every name, number, address and reference below is invented to show the
> shape of a filled report. Nothing here comes from a real property.

| | |
| --- | --- |
| **Date** | 12 / 03 / 2026 |
| **Day** | Thursday |
| **Shift** | Morning |
| **Prepared by** | IT Supervisor (example) |
| **Site** | Example Property |
| **Time sent** | 08:15 |

## 1. Summary

Normal morning. The camera recorder lost two channels for about 40 minutes after a switch port
failed, both back by 07:20. The front desk printer is still streaking and the replacement drum has
been requested.

## 2. System status

| System | Status | Notes |
| --- | --- | --- |
| Property management system (PMS) | OK | Night audit posted at 02:41 |
| PMS interfaces (POS, door locks, call accounting) | OK | No queue |
| Network: core and access switches | Degraded | Port 14 on switch B failed, device moved to port 15 |
| Internet / ISP link | OK | |
| Wi-Fi | OK | 2 APs rebooted on schedule at 04:00 |
| CCTV recording (NVR) | Degraded | Channels 7 and 8 offline 06:38 to 07:20 |
| IP telephony | OK | |
| IPTV | OK | |
| Backup jobs | OK | |
| Email and printing | Degraded | Front desk printer streaking |
| Door access control | OK | |
| Other: guest room tablets | OK | |

**Status key:** OK = normal. Degraded = working with a known fault. Down = not working.

## 3. Incidents

| Time | System | What happened | Action taken | Resolved | Downtime |
| --- | --- | --- | --- | --- | --- |
| 06:38 | CCTV | Channels 7 and 8 dropped, switch port 14 showed errors and then went down | Moved the cable to port 15, confirmed recording on both channels | Yes | 42 min |
| 07:05 | Printing | Front desk printer streaking on every page | Cleaned the drum, streaking reduced but not gone, drum ordered | No | 1 h+ |
| 07:40 | Wi-Fi | Guest reported no Wi-Fi on the 3rd floor | AP3-04 was up; DHCP pool was full. Released stale leases | Yes | 25 min |

## 4. Open issues carried forward

| Opened | System | Issue | Owner | Next step | Age |
| --- | --- | --- | --- | --- | --- |
| 03/03 | Printing | Front desk printer drum worn | IT Supervisor | Drum requested, awaiting delivery | 9 d |
| 02/28 | Network | Switch B port 14 fails intermittently | IT Supervisor | Replace switch B in next maintenance window | 13 d |

## 5. Changes made today

| Time | System | Change | Reason | Changed by |
| --- | --- | --- | --- | --- |
| 06:45 | Network | Camera cable moved from switch B port 14 to port 15 | Port failure | IT Supervisor |
| 07:50 | Network | Released stale DHCP leases | Pool exhausted | IT Supervisor |

## 6. Backup and recovery

- Last successful backup: 12/03/2026 02:00 (PMS database, file server)
- Restore test done today: yes. What was restored: one shared folder from last night, opened and
  checked
- Backup failures or warnings: none

## 7. Purchasing and stores

| Reference | Item | Status | Notes |
| --- | --- | --- | --- |
| REQ-0412 | Printer drum, front desk | Requested | Urgent, streaking affects guest invoices |
| REQ-0409 | 2 x camera power supply | Received | In spares cupboard |

## 8. Vendor tickets

| Vendor | Reference | Opened | Subject | Status | Next action |
| --- | --- | --- | --- | --- | --- |
| Network vendor | T-88213 | 03/02 | Switch B port fault | Open | Engineer visit requested for 15/03 |
| ISP | ISP-5590 | 11/03 | Intermittent packet loss evenings | Monitoring | Log kept, no callback yet |

## 9. Devices and spares

| Device | Serial | Area | Action | Replaced by |
| --- | --- | --- | --- | --- |
| Camera PSU | EX-000123 | Corridor 3 | Replaced | IT Supervisor |
| Switch B port 14 | EX-000456 | Rack | Port retired, device moved | IT Supervisor |

## 10. Handover

- Watch switch B. If port 14 or 15 fails again, move the cameras to port 16 and escalate the
  replacement visit.
- Front desk printer: drum arriving this week. Until then, invoices may need reprinting.
- ISP packet loss: keep the evening log, the ticket is still open.

**Handed over to:** Evening shift, IT (example)  **Time:** 08:10

## 11. Sign-off

| Role | Name | Signature | Time |
| --- | --- | --- | --- |
| Prepared by | IT Supervisor (example) | | 08:12 |
| Reviewed by | IT Manager (example) | | 09:00 |
