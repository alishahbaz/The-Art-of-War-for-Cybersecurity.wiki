# 05 — Risk Prioritization

[Home](Home.md)

> “The supreme art of war is to subdue the enemy without fighting.”

## Plain English

You cannot defend everything equally. Pick your battles. Protect what matters most, and avoid unnecessary conflicts.

In cybersecurity, this means identifying your **crown jewels**: the data, systems, and capabilities that would hurt the most if compromised.

## Cybersecurity Translation

Risk prioritization means using evidence, not guesswork, to decide where to invest security effort.

| Question | Why it matters |
|---|---|
| What would be most damaging to lose? | Protects business-critical assets |
| What is most likely to be attacked? | Focuses effort on realistic threats |
| What controls reduce risk the most? | Improves return on security investment |

```mermaid
flowchart TD
  A["All systems and data"] --> B["Business impact"]
  A --> C["Likelihood of compromise"]
  B --> D["Risk score"]
  C --> D
  D --> E["Crown jewels"]
  D --> F["Other assets"]
  E --> G["Highest priority controls"]
  F --> H["Proportionate controls"]
```

## What to do

1. Identify mission-critical applications and data.
2. Ask business owners: “What happens if this is stolen, damaged, or unavailable?”
3. Rank assets by impact and likelihood.
4. Protect crown jewels with stronger controls first.
5. Use risk analysis to justify budget and priorities.
6. Re-evaluate priorities as the business changes.

## Checklist

- [ ] Do we have a list of crown jewels?
- [ ] Are critical assets owned by business leaders?
- [ ] Are high-risk assets receiving the strongest controls?
- [ ] Do we use risk data to guide security projects?
- [ ] Are priorities reviewed at least quarterly?

**Previous:** [04-Speed-and-Adaptability](04-Speed-and-Adaptability.md) | **Next:** [06-Monitoring-and-Segmentation](06-Monitoring-and-Segmentation.md)
