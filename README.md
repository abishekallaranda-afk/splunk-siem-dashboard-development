# Splunk SIEM Dashboard Development

Design and build of Splunk dashboards for security control monitoring, automated evidence collection, and audit/compliance reporting in a multi-tenant SOC environment.

## Objective

SOC teams generate large volumes of security-relevant evidence (auth logs, access reviews, alert dispositions) that auditors and compliance frameworks require on demand. Manually assembling this evidence is slow and error-prone. This project builds Splunk dashboards that continuously surface the right data, cutting the time needed to produce audit-ready evidence.

## Approach

1. **Requirements gathering** — mapped recurring audit/compliance evidence requests (access reviews, alert-to-resolution timelines, control coverage) to available log sources.
2. **Data source mapping** — identified the relevant indexes/sourcetypes (auth, endpoint, network, ticketing) needed to populate each dashboard panel.
3. **Correlation rule design** — built SPL searches and correlation rules to detect anomalies and reduce noise before it reaches analysts.
4. **Dashboard construction** — built panels in Splunk (timecharts, single-value KPIs, tables) covering alert volume, MTTD/MTTR trends, and control status.
5. **Evidence automation** — scheduled saved searches to export evidence packages automatically, removing manual screenshot/export steps from the audit prep process.

## Example SPL Patterns

```spl
# Alert volume and false-positive rate by correlation rule
index=security sourcetype=alerts
| stats count as total_alerts, count(eval(disposition="false_positive")) as fp_count by rule_name
| eval fp_rate=round((fp_count/total_alerts)*100, 1)
| sort -total_alerts
```

```spl
# Mean Time to Detect (MTTD) trend, weekly
index=security sourcetype=incidents
| eval mttd_minutes=(detect_time-event_time)/60
| timechart span=1w avg(mttd_minutes) as avg_mttd
```

## Outcomes

- Reduced false-positive alert volume through refined correlation rule tuning
- Cut manual evidence-gathering time ahead of audits and compliance reviews
- Gave analysts a single-pane view of control health instead of ad-hoc log searches

## Tools

Splunk (SPL, dashboards, correlation rules, scheduled searches), ServiceNow (evidence/ticket linkage)

---
*Note: This write-up describes methodology and generalized/sample queries only. No proprietary employer data, log samples, or internal configurations are included.*
