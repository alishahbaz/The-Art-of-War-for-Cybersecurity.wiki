# 03 — Cyber Deception

[Home](Home.md)

> “All warfare is based on deception.”

## Plain English

Sometimes the best defense is to let attackers waste time on fake targets while you watch them. Deception can reveal their goals and methods.

## Cybersecurity Translation

Cyber deception creates controlled, non-production traps. When an attacker touches them, you get an early alert.

| Deception type | Example | What it does |
|---|---|---|
| Honeypot | Fake server, fake database, fake admin panel | Draws attackers away from real assets |
| Honey token | Fake API key, fake credential, fake user | Alerts immediately when used |
| Canary file | Fake `password.xls`, `salaries.csv`, `secrets.txt` | Detects if someone opens or moves sensitive-looking data |

```mermaid
flowchart LR
  A["Real environment"] --> B["Honeypot"]
  A --> C["Honey token"]
  A --> D["Canary file"]
  B --> E["Attacker touches fake target"]
  C --> E
  D --> E
  E --> F["Alert and learn TTPs"]
```

## What to do

1. Deploy honeypots in places where attackers may look for easy access.
2. Place honey tokens in code repositories, cloud configs, and file shares.
3. Add canary files in sensitive directories, such as finance, HR, legal, or engineering.
4. Connect every trap to an alerting pipeline.
5. Treat any use of a honey token or canary file as a security incident.
6. Use deception data to improve detection rules and understand attacker behavior.

## Important note

Use deception ethically and lawfully. Traps should be non-production, properly documented, and aligned with your legal and compliance requirements.

## Checklist

- [ ] Do we have at least one honeypot or decoy system?
- [ ] Do we use honey tokens in cloud or code?
- [ ] Do canary files alert when accessed?
- [ ] Are deception alerts routed to the response team?
- [ ] Is deception usage documented and approved?

**Previous:** [02-Prevention-First-Security](02-Prevention-First-Security.md) | **Next:** [04-Speed-and-Adaptability](04-Speed-and-Adaptability.md)
