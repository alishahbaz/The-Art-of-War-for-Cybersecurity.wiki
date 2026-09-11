# 02 — Prevention-First Security

[Home](Home.md)

> “The victorious warrior wins first, then goes to war.”

## Plain English

The best battle is the one you win before it starts. In security, the best incident is the one that never happens.

Prevention is more efficient than reacting after you are breached.

## Cybersecurity Translation

Prevention means reducing the opportunities an attacker can use.

| Prevention idea | Security practice |
|---|---|
| Remove weaknesses | Patching, vulnerability remediation |
| Remove easy paths | Hardening, least privilege, disabling unused services |
| Make entry harder | MFA, passkeys, identity protection |
| Assume breach | Zero trust architecture, continuous verification |

```mermaid
flowchart TD
  A["Win before battle"] --> B["Patch vulnerabilities"]
  A --> C["Harden systems"]
  A --> D["MFA and passkeys"]
  A --> E["Zero trust access"]
  B --> F["Fewer successful attacks"]
  C --> F
  D --> F
  E --> F
```

## What to do

1. Keep a patching process with clear deadlines for critical vulnerabilities.
2. Harden servers, containers, cloud configurations, and endpoints.
3. Remove default credentials, unused accounts, and unnecessary permissions.
4. Require MFA for all remote access, admin access, and sensitive applications.
5. Use passkeys where possible to reduce phishing risk.
6. Build zero trust practices: verify identity, device, and context before access.
7. Treat any incident response as a sign that prevention missed something.

## Checklist

- [ ] Are critical patches applied quickly?
- [ ] Are systems hardened against common exploits?
- [ ] Is MFA enforced for privileged and remote access?
- [ ] Do we assume breach in our architecture?
- [ ] Are unnecessary services and permissions disabled?

**Previous:** [01-Know-Your-Enemy](01-Know-Your-Enemy.md) | **Next:** [03-Cyber-Deception](03-Cyber-Deception.md)
