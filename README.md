# AgriYukt Service Management (sample)

Sample SLA, incident log and runbook for AgriYukt, a B2B agri marketplace app live on the Play Store. Written as a self study exercise in ITIL 4 and SLA basics. This is practice material and not a signed contract. Incident data is sample data.

## 1. Service description
AgriYukt connects farmers and buyers. Users: 20+ farmers, 10+ buyers across 3 districts. Data is hosted on AWS (migrated from Supabase).

## 2. Service targets
| Item | Target |
|---|---|
| Availability | 99.5% per month (about 3.6 hours downtime allowed) |
| Support hours | 9 AM to 9 PM IST, 7 days |
| Incident reporting | In app feedback, WhatsApp, email |

## 3. Priority matrix
| Priority | Meaning | Example | Response | Resolution |
|---|---|---|---|---|
| P1 | App down or orders failing | Login fails for all users | 30 min | 4 hours |
| P2 | Major feature broken | Image upload fails | 2 hours | 24 hours |
| P3 | Minor issue | Wrong label on a filter | 1 day | 5 days |

## 4. Escalation
1. First responder: on duty team member.
2. If not resolved in half the target time: team lead.
3. P1 incidents: all 4 members are alerted by email and WhatsApp.

## 5. Process (ITIL 4 basics)
* **Incident management:** restore service fast, then log it.
* **Problem management:** find the root cause of repeated incidents so they stop.
* **Change management:** test and record every change, such as a data migration, before release.

## 6. Reporting
Monthly: number of incidents per priority, average time to resolve, SLA met %. See incident_log.xlsx.

## 7. What I learned
Short notes on what I studied and one improvement I would make to AgriYukt monitoring.
