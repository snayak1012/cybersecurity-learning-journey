# Room: Defensive Security Intro — TryHackMe

## Objective
Investigate a simulated security alert in a Security Operations Center (SOC) dashboard, trace a malicious IP address, and block the attacker.

## Steps Taken
1. **Alert Triage:** Monitored the SIEM/alert dashboard to spot suspicious login activity and identify an ongoing brute-force/unauthorized access attempt.
2. **Threat Intelligence:** Extracted the attacker's source IP address from the alert logs and checked its reputation to confirm it was malicious.
3. **Containment & Mitigation:** Added the malicious IP address to the firewall blocklist to immediately stop the attack and secure the system.

## Key Security Takeaways
- **SIEM & Alerting:** Security teams rely on centralized log monitoring to detect abnormal behavior in real time.
- **Incident Response Lifecycle:** Detecting an alert is only step one—analysts must verify the threat (trace the IP) and contain it (block the IP) before damage spreads.
