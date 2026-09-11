# 01 — Know Your Enemy

[Home](Home.md)

> “If you know the enemy and know yourself, you need not fear the result of a hundred battles.”

## Plain English

Security is a knowledge game. You need to understand:

- **Who you are**: your assets, systems, data, users, and weaknesses
- **Who they are**: the attackers, their motives, tools, and tactics

If you know both, you can defend more intelligently.

## Cybersecurity Translation

| Sun Tzu idea | Modern security practice |
|---|---|
| Know yourself | Asset inventory, attack surface management, vulnerability management |
| Know the enemy | Threat intelligence, adversary TTPs, malicious campaigns, threat actors |
| Fear less from knowledge | Better prioritization, faster detection, stronger defenses |

*Note: TTPs means **Tactics, Techniques, and Procedures** used by attackers.*

```mermaid
flowchart LR
  A["Asset inventory"] --> B["Attack surface map"]
  B --> C["Weaknesses"]
  D["Threat actors"] --> E["TTPs"]
  E --> F["Motivations"]
  C --> G["Threat intelligence"]
  F --> G
  G --> H["Better defenses"]
```

## What to do

1. Build an inventory of systems, data, identities, cloud accounts, and third parties.
2. Map your external-facing attack surface: domains, APIs, IP addresses, cloud buckets, apps.
3. Track known vulnerabilities and prioritize them by exposure and business impact.
4. Monitor threat intelligence for attacks targeting your industry.
5. Document adversary TTPs: phishing, credential theft, ransomware, supply chain attacks, etc.
6. Use red teaming and tabletop exercises to test assumptions.

## Checklist

- [ ] Do we know our critical assets?
- [ ] Do we know what is publicly accessible?
- [ ] Are we tracking known attacker TTPs?
- [ ] Do we have a threat intelligence feed or trusted source?
- [ ] Do we update our risk picture regularly?

**Previous:** [Home](Home.md) | **Next:** [02-Prevention-First-Security](02-Prevention-First-Security.md)
