# 06 — Monitoring and Segmentation

[Home](Home.md)

> “He who occupies the field of battle first and awaits his enemy is at ease.”

## Plain English

You need to control the terrain. If you have good positioning, you can see attacks coming and make it harder for attackers to move.

In cybersecurity, this means:

- Monitoring your environment so you can see activity
- Segmenting your network so attackers cannot move freely

## Cybersecurity Translation

Visibility and segmentation give you the “high ground.”

| Concept | Security practice |
|---|---|
| See the battlefield | Logging, monitoring, SIEM, endpoint detection, cloud audit logs |
| Control the terrain | Network segmentation, DMZs, microsegmentation |
| Force attackers through choke points | Firewalls, proxies, API gateways, identity boundaries |
| Verify before trust | Zero trust access models |

```mermaid
flowchart LR
  I["Internet"] --> DMZ["DMZ / untrusted zone"]
  DMZ --> GATE["Choke point: firewall, WAF, proxy, monitor"]
  GATE --> INT["Internal / more trusted zone"]
  MON["Monitoring and alerting"] --> GATE
  MON --> INT
```

## What to do

1. Collect logs from endpoints, servers, cloud, identity, network, and applications.
2. Use a SIEM or security monitoring platform to correlate events.
3. Use AI or analytics to reduce noise and improve signal.
4. Segment networks by function, risk, or data sensitivity.
5. Place public-facing services in a DMZ.
6. Restrict east-west traffic between internal zones.
7. Monitor choke points heavily: firewalls, proxies, gateways, API endpoints.
8. Apply zero trust: verify every access request, even from inside the network.

## Checklist

- [ ] Can we see activity across critical systems?
- [ ] Are public-facing services isolated in a DMZ?
- [ ] Is internal network traffic segmented?
- [ ] Do we monitor gateways and choke points?
- [ ] Is access verified continuously?

**Previous:** [05-Risk-Prioritization](05-Risk-Prioritization.md) | **Next:** [07-Security-Leadership](07-Security-Leadership.md)
