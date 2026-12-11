# Brigantium — Photoreal 4D Construction Sequences

## One-liner

Turn the construction progress data we already track into photorealistic, schedule-accurate animations, using AI for realism and our own geometry for truth.

---

## The problem

Construction visualization is stuck between two bad options:

1. **Legacy renders** (including ours today) are fast and accurate, but they look dated. Owners, investors and clients ignore them or don't trust them to show what the site will really look like.
2. **Heavy engines** (Unreal, Twinmotion, V-Ray pipelines) look great but need specialists, powerful hardware and days of work per animation. That doesn't fit a monthly progress-reporting cycle.

Generic AI rendering tools (Veras, Render AI, D5, etc.) are fast and pretty, but they:

- Render the **finished building**, not the site at week 12 vs. week 20.
- **Hallucinate geometry.** That's fine for marketing, but a liability in progress reporting.
- Have **no connection to the schedule** or to what has actually been built.

**Pain to quantify in discovery:** hours and cost per animation today, how often visuals get used in owner reports, and how many decisions they actually support.

---

## Our solution

A platform that takes the **BIM model + construction schedule + progress status** and produces **photoreal animations of each construction phase**. It's accurate to the plan and fast enough to generate every reporting cycle.

### How it works (hybrid pipeline)

```
BIM model + 4D schedule + progress data
            │
            ▼
Plug the model to improve the photorealism
            │
            ▼
add some visuals, and dev look of the project
            │
            ▼

    Final scene rendered
            ▼
```

---

## Why us (the moat)

- **We already own the data:** models, schedules and progress status. Generic AI tools don't have it.
- **The 4D sequence is the product.** Showing the site as it is or will be at a given date is something single-image tools can't do.
- **Construction-specific realism over time:** scaffolding, formwork, rebar, cranes and site logistics. Generic models render these badly. With paired data (our models + real site photos) we can fine-tune for them later.

