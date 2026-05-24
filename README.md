# branding-brief

A **Cowork skill** that guides users through an interactive branding exercise — section by section — and compiles everything into a structured brand brief at the end.

---

## What it does

When triggered, this skill runs a guided discovery session across seven brand dimensions:

1. **History & Competency** — origin story, founding team, core strength
2. **Mission** — why the company exists and where it's headed
3. **Vision** — future goals and core values
4. **Brand Character** — archetype selection from 12 options (via interactive UI)
5. **Brand Personality** — seven spectrum sliders (via interactive UI)
6. **Target Audience** — detailed customer persona (via interactive UI)
7. **Unique Selling Proposition** — positioning and differentiation

Open-ended questions are asked conversationally. Structured choices (archetypes, spectrums, demographics) use Cowork's interactive feedback UI for a cleaner experience.

At the end, Claude compiles all answers into a **Brand Brief Summary** ready to hand off for document generation.

---

## Installation

### Requirements

- [Claude Desktop](https://claude.ai/download) with **Cowork mode** enabled

### Install the skill

1. Download [`branding-brief.skill`](./branding-brief.skill) from this repository
2. Open **Claude Desktop**
3. Go to **Settings → Skills**
4. Click **Install Skill** and select the downloaded `.skill` file
5. The skill will appear in your available skills list

### Trigger the skill

Once installed, start a new Cowork session and say something like:

- *"Let's do the branding exercise"*
- *"I want to create a brand brief"*
- *"Help me define my brand identity"*
- *"Walk me through the branding questionnaire"*

Claude will begin the guided session automatically.

---

## File structure

```
branding-brief/
└── SKILL.md        # Skill instructions and session flow
```

---

## Roadmap

- **Part 2 (coming soon):** Automatic generation of a formatted branding brief document (Word, PDF, or PowerPoint) from the collected answers

---

## License

MIT
