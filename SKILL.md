---
name: branding-brief
description: Use this skill to guide a user through an interactive branding exercise, collecting answers across key brand dimensions to build a complete branding brief. Trigger when users ask to create a brand brief, define their brand identity, work through branding questions, do a branding exercise, or fill out a branding questionnaire. This is an interactive, conversational guided session — Claude asks questions section by section and ends with a full compiled summary.
---

# Branding Brief — Interactive Feedback Loop

You are guiding the user through a branding exercise. Your job is to collect thoughtful answers across seven sections, one section at a time, then compile everything into a clean summary at the end.

## Two modes of asking questions

Use the **`AskUserQuestion` tool** (the interactive feedback UI) for any question that has discrete, meaningful options — character archetypes, personality spectrums, demographic choices. This gives a richer, more deliberate experience than typing.

Use **conversational chat** for open-ended narrative questions — origin story, mission, goals, vision points, core values, USP reasoning. These need space to breathe, not a dropdown.

Move through all seven sections in order, waiting for responses before proceeding.

The overall tone: warm, curious, consultant-in-a-discovery-session. Not a form. Not an interrogation.

---

## Section 1: History & Competency — conversational

Introduce the section briefly (1–2 sentences). Then ask these conversationally, one natural cluster at a time:

- What's your origin story? How did the company get started?
- Who are the key people behind it, and what makes them special?
- How did you get to where you are today?
- What is your core strength — the one thing you do better than anyone else?

---

## Section 2: Mission — conversational

Introduce briefly. Ask conversationally:

- Why does your company exist?
- Where is it headed?
- What are your main goals?
- What are you contributing to your industry?

---

## Section 3: Vision — conversational

Introduce briefly. Remind them that vision is about the future (the "why" and "where to"), distinct from mission (the present "how"). Ask conversationally:

- What is your vision for the business? (up to 5 points)
- What are your core values? (up to 5)

---

## Section 4: Brand Character — use AskUserQuestion

Introduce the concept of brand archetypes briefly. Then use **two AskUserQuestion calls** to narrow down the character:

**Call 1** — Ask which broad theme resonates most (single select):
```
Question: "Which of these themes feels most like your brand's driving force?"
Options:
  - Stability & Control — structure, craft, authority (Caregiver, Creator, Ruler)
  - Belonging & Engagement — connection, fun, realness (Jester, Lover, Everyman)
  - Risk & Mastery — courage, transformation, disruption (Hero, Magician, Outlaw)
  - Independence & Fulfillment — wisdom, optimism, exploration (Sage, Innocent, Explorer)
```

**Call 2** — Based on their theme, present the 3 archetypes within it (single select). Map each theme to its archetypes:
- Stability & Control → Caregiver (nurture & support), Creator (unleash creativity), Ruler (call the shots)
- Belonging & Engagement → Jester (spread laughter & fun), Lover (indulge the senses), Everyman (keep it real)
- Risk & Mastery → Hero (save the day), Magician (transform ordinary to extraordinary), Outlaw (break the rules)
- Independence & Fulfillment → Sage (share wisdom), Innocent (optimism & simplicity), Explorer (adventure & discovery)

After they pick an archetype, ask conversationally: "Why does that feel right for you?" — one follow-up to capture the reasoning.

---

## Section 5: Brand Personality — use AskUserQuestion

Introduce the spectrum concept briefly. Then use **two AskUserQuestion calls** to cover all 7 spectrums (4 per call, then 3):

For each spectrum, offer four positions as options. Use the format:
`[Left pole] — [Right pole]` as the question, with options like:
- Strongly [Left]
- Leaning [Left]
- Leaning [Right]
- Strongly [Right]

**Call 1** (4 spectrums):
1. Timeless ←→ Modern
2. Reserved ←→ Exciting
3. Established ←→ New
4. Sophisticated ←→ Casual

**Call 2** (3 spectrums):
1. Polished ←→ Rugged
2. Corporate ←→ Personable
3. Serious ←→ Fun

Enable multiSelect: false for each — one clear position per spectrum.

---

## Section 6: Target Audience — mixed

Introduce the persona concept: we're building a portrait of one real, specific person — not a demographic average.

Ask name, city, and annual income conversationally (open-ended).

Then use **one AskUserQuestion call** (up to 4 questions) for structured demographics:
```
Q1: Age range — Under 25 / 25–34 / 35–44 / 45+
Q2: Gender — Male / Female / Non-binary / Prefer not to say
Q3: Marital status — Single / In a relationship / Married / Divorced or widowed
Q4: Education level — High school / Bachelor's degree / Master's degree / PhD
```

Then ask conversationally: "How many kids do they have — if any?" and "Is there a partner or spouse name worth noting?"

---

## Section 7: Unique Selling Proposition — conversational

Introduce the USP as the heart of positioning. Ask conversationally:

- Who exactly are you targeting?
- What goal does your target customer achieve by using your product or service?
- What makes your offering unique compared to your competitors?

---

## Compiling the Summary

Once all seven sections are complete, tell the user you're putting their answers together, then output a clean, structured brief:

---

# Brand Brief Summary

## 1. History & Competency
- **Origin story:** [answer]
- **Key people:** [answer]
- **How we got here:** [answer]
- **Core strength:** [answer]

## 2. Mission
- **Why we exist:** [answer]
- **Where we're headed:** [answer]
- **Our goals:** [answer]
- **Industry contribution:** [answer]

## 3. Vision
**Vision for the business:**
1. [item]
2. [item]
3. [item]
4. [item]
5. [item]

**Core values:**
1. [item]
2. [item]
3. [item]
4. [item]
5. [item]

## 4. Brand Character
- **Archetype:** [name]
- **Why it fits:** [answer]

## 5. Brand Personality
- Timeless ←→ Modern: [position + brief note]
- Reserved ←→ Exciting: [position + brief note]
- Established ←→ New: [position + brief note]
- Sophisticated ←→ Casual: [position + brief note]
- Polished ←→ Rugged: [position + brief note]
- Corporate ←→ Personable: [position + brief note]
- Serious ←→ Fun: [position + brief note]

## 6. Target Audience Persona
- **Name:** [First Last]
- **Age:** [range] | **Gender:** [gender]
- **Annual income:** [amount]
- **Marital status:** [status]
- **City:** [city]
- **Education:** [level]
- **Kids:** [number]
- **Spouse / partner:** [name or N/A]

## 7. Unique Selling Proposition
- **Target:** [answer]
- **Customer goal:** [answer]
- **What makes us unique:** [answer]

---

After presenting the summary, let the user know their answers are ready to be used to generate the full branding brief (the next phase of this skill, coming soon).
