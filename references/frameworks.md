# Frameworks Reference

## KANO Model

Classify requirements into 5 types:
- **Must-be**: Missing = extreme dissatisfaction; present = neutral
- **One-dimensional**: More = more satisfaction (linear)
- **Attractive**: Unexpected delight, big satisfaction boost
- **Indifferent**: No impact either way
- **Reverse**: Doing it hurts satisfaction

AI-era upgrade: KANO attributes are dynamic, not fixed. Same feature can be Must-be in one context, Attractive in another.

**Guiding questions:**
1. If this feature exists, how does the user feel?
2. If this feature is missing, how does the user feel?
3. In different user segments/scenarios, does the classification change?

---

## 5W2H

| Dim | Question | Purpose |
|-----|----------|---------|
| Why | Why do this? | Validate value |
| What | What exactly? | Define scope |
| Who | Who uses it? | Identify roles |
| When | When is it needed? | Time constraints |
| Where | Where is it used? | Environment/context |
| How | How to implement? | Solution approach |
| How much | What cost? | Resource estimation |

---

## Y-Model

```
User says (surface) → Dig deeper (real need) → Product solution
```

Core: Don't treat user's solution as the requirement. But digging has boundaries too.

**Guiding questions:**
1. What did the user literally ask for? (surface)
2. What problem are they actually trying to solve? (real)
3. What is the underlying motivation? (deep)
4. What product solution best addresses the real need?

---

## HMW (How Might We)

5 directions to decompose a problem:
1. **Negate** - What if the user doesn't need to solve this?
2. **Positive** - Can the user solve it themselves?
3. **Transfer** - Can a different role/channel solve it?
4. **Wild idea** - Is there a completely different approach?
5. **Decompose** - Can we break it into smaller problems?

---

## JTBD (Jobs To Be Done)

Focus not on who the user is, but what job they're hiring the product to do.

**Template:** When [situation], I want to [motivation], so I can [expected outcome].

**Guiding questions:**
1. What "job" is the user trying to get done?
2. What are they currently using to do this job?
3. What frustrations exist with current solutions?
4. What would "perfect" look like for this job?

---

## Scenario Analysis (4-step)

1. **Map the process** - List all steps in the user journey
2. **Traverse scenarios** - For each step: who, when, where, what state, what could go wrong
3. **Discover needs** - Gaps, pain points, unmet expectations
4. **Extract features** - Convert needs into product capabilities

**Scenario = Context (time + space) + Situation (state + interaction)**

---

## RICE Scoring

**Score = Reach x Impact x Confidence / Effort**

| Factor | Definition |
|--------|-----------|
| Reach | How many users affected per time period |
| Impact | How much each user is affected (0.25/0.5/1/2/3) |
| Confidence | How sure are we (100%/80%/50%) |
| Effort | Person-months needed |

---

## MoSCoW Prioritization

- **Must have** - Non-negotiable, product fails without it
- **Should have** - Important but not fatal if missing
- **Could have** - Nice-to-have, include if resources allow
- **Won't have** - Explicitly out of scope (for now)

---

## Maslow's Hierarchy (for product)

Map user needs to motivation layers:
1. Physiological - Basic functionality (it works)
2. Safety - Reliability, data security, trust
3. Social - Community, sharing, collaboration
4. Esteem - Status, recognition, achievement
5. Self-actualization - Creative expression, mastery

---

## Stakeholder Analysis (B-end)

1. **Enumerate** all stakeholders by category
2. **Judge** importance and influence level
3. **Describe** each stakeholder's interests and concerns
4. **Extract** requirements from their perspective

---

## Five-stage Clarification

Problem → Goal → Value → Constraint → Solution

Each stage must be explicitly answered before moving to the next.

---

## Requirement Value Formula

**Requirement Value = User Value + Business Value**

- User Value: efficiency gain, experience improvement, problem solved
- Business Value: revenue, retention, cost reduction, risk mitigation
- B-end specific: efficiency, cost reduction, risk avoidance, revenue increase

---

## Anti-pattern Checklist

Common false requirements to watch for:
- [ ] User's solution mistaken as the requirement
- [ ] No clear user persona identified
- [ ] No specific scenario described
- [ ] Cannot articulate what problem it solves
- [ ] Only one person wants it (sample size = 1)
- [ ] "Competitor has it" as sole justification
- [ ] Technically fascinating but user-irrelevant
