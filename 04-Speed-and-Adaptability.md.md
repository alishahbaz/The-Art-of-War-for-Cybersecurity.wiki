# 04 — Speed and Adaptability

[Home](Home.md)

> “Speed is the essence of war.”

## Plain English

Attackers are fast. With automation and AI, they can move at machine speed. Defenders must also be fast and adaptable, not slow and rigid.

If it takes months to find and contain a breach, attackers have too much time to cause damage.

## Cybersecurity Translation

Security operations need to shorten:

- **Mean Time to Identify (MTTI)**: time from attack to awareness
- **Mean Time to Contain (MTTC)**: time from awareness to stopping the spread
- **Mean Time to Recover (MTTR)**: time to return to normal operations

```mermaid
flowchart LR
  A["T0: Attack occurs"] -- "Mean time to identify" --> B["T1: Identified"]
  B -- "Mean time to contain" --> C["T2: Contained"]
  C -- "Recovery" --> D["T3: Normal operations"]
```

## Why speed matters

- Attackers automate scanning, exploitation, and credential theft.
- AI can help attackers find vulnerabilities and create convincing phishing.
- Slow defenses give attackers time to move laterally and exfiltrate data.
- Rigid compliance alone is not enough if you cannot adapt to new tactics.

## What to do

1. Automate repetitive detection and triage work.
2. Use SOAR playbooks for common incidents: compromised credentials, malware, data access anomalies.
3. Improve logging so you can identify problems faster.
4. Practice incident response regularly with realistic scenarios.
5. Use threat intelligence to update detection rules.
6. Review MTTI, MTTC, and MTTR monthly.
7. Combine compliance with continuous adaptive security.

## Checklist

- [ ] Do we know our average time to identify incidents?
- [ ] Do we know our average time to contain incidents?
- [ ] Are alerts automatically triaged?
- [ ] Do response playbooks exist for common attacks?
- [ ] Do we test and adapt after each incident?

**Previous:** [03-Cyber-Deception](03-Cyber-Deception.md) | **Next:** [05-Risk-Prioritization](05-Risk-Prioritization.md)
