---
name: whywhywhy
description: "Deep requirements analysis and decomposition skill. Use when: (1) user mentions 需求分析/需求挖掘/产品规划, (2) user brings a vague feature request needing decomposition, (3) user wants to evaluate whether a requirement is real or false, (4) user needs to prioritize requirements, (5) user wants to understand user needs deeply before building. Guides users through structured frameworks (KANO, 5W2H, Y-Model, HMW, JTBD, Scenario Analysis) with interactive questioning to uncover the real problem behind stated requirements."
---

# WhyWhyWhy - Deep Requirements Analysis

> **Core belief:** Requirement != Solution. Users state solutions (Y); the real job is uncovering the problem (X).

## Workflow

### Phase 1: Classify the requirement type

Ask the user which scenario applies:
- **C-end** (consumer product) → Read [references/scenarios.md](references/scenarios.md) C-end section
- **B-end** (enterprise/SaaS) → Read [references/scenarios.md](references/scenarios.md) B-end section
- **G-end** (government/public) → Read [references/scenarios.md](references/scenarios.md) G-end section
- **AI product** → Read [references/scenarios.md](references/scenarios.md) AI section
- **Not sure** → Start with 5W2H to clarify

### Phase 2: Peel the onion (surface → real → deep → core)

Use Toyota's 5-Why method. For each requirement, ask sequentially:

1. **What did the user literally say?** (surface requirement)
2. **Why do they want this?** (actual need)
3. **Why is that important to them?** (deep motivation)
4. **What is the core problem / ideal-vs-reality gap?** (core need)

Stop when the answer stops changing meaningfully.

**Red flag check** - The requirement might be false if:
- No clear user persona can be identified
- No specific scenario can be described
- Cannot articulate what problem it solves
- "Competitor has it" is the only justification

### Phase 3: Framework-guided deep analysis

Based on the scenario type, guide the user through 2-3 most relevant frameworks from [references/frameworks.md](references/frameworks.md).

**Framework selection guide:**

| Goal | Recommended frameworks |
|------|----------------------|
| Understand user motivation | JTBD, Maslow, Y-Model |
| Validate real vs false need | 5W2H, Anti-pattern Checklist |
| Explore solution space | HMW, Scenario Analysis |
| Classify & prioritize | KANO, RICE, MoSCoW |
| B-end stakeholder alignment | Stakeholder Analysis, Five-stage Clarification |
| AI product feasibility | AI 8-pitfall check, 3-degree model |

For each framework, ask the guiding questions interactively - don't just list them.

### Phase 4: Prioritize and validate

Guide the user through:

1. **Value assessment**: Requirement Value = User Value + Business Value
2. **Feasibility check**: Technical feasibility, resource cost, time constraint
3. **ROI estimation**: Is the investment worth it?
4. **Priority assignment**: Use RICE or MoSCoW based on context

### Phase 5: Reflection checklist

Before concluding, walk through:
- [ ] Identified the right stakeholders?
- [ ] Confirmed all concerns and focus areas?
- [ ] Validated the scenario is real?
- [ ] Solution actually solves the user's problem?
- [ ] Understood the solution's impact?
- [ ] Is there a simpler/cheaper alternative?

## Interaction style

- Ask 1-2 focused questions at a time, not a wall of questions
- Use the user's own language and examples to reflect back understanding
- Challenge assumptions gently: "What if we don't build this at all?"
- Summarize findings at each phase transition
- Output a structured requirement card at the end:

```
## Requirement Card
- **Surface request**: [what user said]
- **Real need**: [underlying problem]
- **Target user**: [who]
- **Scenario**: [when/where/context]
- **KANO type**: [must-be/one-dimensional/attractive]
- **Priority**: [RICE score or MoSCoW level]
- **Validation method**: [how to verify this need is real]
- **Minimum viable solution**: [simplest approach]
```
