# Aegis NG

A browser-based prototype of a combined SIEM and SOAR console.

> **Demo only.** All alerts and response actions are simulated. The project does not connect to any vendor product.

## Features
- **Four agents:** Collector, Analyst, Responder and Learner (rule-based JavaScript, not AI models)
- **SIEM source labels:** Splunk, CrowdStrike NG-SIEM, QRadar, Microsoft Sentinel, SentinelOne, Wazuh
- **SOAR engine selector:** Splunk SOAR, Falcon Fusion, Sentinel playbooks, Cortex XSOAR
- **Human approval** before host isolation or session revocation
- **Feedback learning:** True/False verdicts adjust detection weights
- **Threat intel:** paste IPs or CVE IDs, or load a feed file such as CISA KEV
- **Hourly tuning:** adjusts the alert threshold once there are at least 5 verdicts

## Run it
Open `aegis-ng-siem-soar.html` in a modern browser. No build step or server is needed.

## Limitations
- No live internet learning; threat intel is added manually
- Tuning runs only while the page is open, with one catch-up run on return
- Learned data stays in your browser's local storage

## Roadmap
- [ ] Wazuh API integration
- [ ] Backend with scheduled threat feed ingestion
- [ ] LLM-powered agents
- [ ] Audit log and role-based access

## Disclaimer
Product names are trademarks of their respective owners. This project is not affiliated with or endorsed by them.
