# AI Unlocked — Course Design Spec

**Date:** 2026-05-25
**Project:** Sporting Chance Project — AI Education Course
**Status:** Approved

---

## 1. Overview

**Course name:** AI Unlocked
**Organisation:** Sporting Chance Project (sportingchanceproject.co.uk)
**Audience:** Young people (students) served by Sporting Chance — including those with Special Educational Needs (SEN) and learners who struggle with traditional education
**Format:** Static website — works on mobile, no login required
**Underlying methodology:** ICM (Interpretable Context Methodology) used to structure the build pipeline
**AI tool featured:** Google Gemini

---

## 2. Goals

- Demystify AI for young people with little or no prior knowledge
- Build confidence with Gemini through practical, hands-on activities
- Use language and examples relevant to real life (jobs, money, creativity, planning)
- Keep each module under 20 minutes — low commitment, high completion
- Reflect Sporting Chance's values: practical, non-judgmental, life-skills focused

---

## 3. Tone and Voice

- Warm, direct, and conversational — written like a knowledgeable mate
- Plain English only — no jargon, no technical terms without explanation
- Short sentences and paragraphs throughout
- Examples drawn from everyday life: jobs, social media, sport, music, money, travel
- Encouraging but not patronising — treats learners as capable adults

---

## 4. Course Structure

4 modules, each under 20 minutes. Progressive — zero to confident.

### Module 1 — "What even is AI?"
**Goal:** Remove fear and mystery. Learner can explain AI in their own words by the end.

**Content:**
- AI is already in their daily life — Spotify, TikTok, autocorrect, Google Maps
- What makes it "intelligent" — learns from patterns, not fixed rules
- What Google Gemini is — free, works on any device, part of Google
- What AI can and cannot do — not magic, not human, makes mistakes

**Activity:** "Spot the AI" — a 5-question quiz identifying which everyday things use AI

---

### Module 2 — "Your first conversation"
**Goal:** Get the learner talking to Gemini within the first 5 minutes.

**Content:**
- How to open Gemini (gemini.google.com or the mobile app)
- What a prompt is — just a message, like texting a friend
- Vague vs good prompts — side-by-side examples
  - Vague: "help me"
  - Good: "help me write a text to my manager asking for a day off"
- More real-life prompt examples

**Activity:** Three starter prompts to try — one fun, one useful, one creative

---

### Module 3 — "Gemini helps me"
**Goal:** Connect AI directly to things the learner actually cares about.

**Content:**
- Writing or improving a CV or cover letter
- Preparing for a job interview (Gemini quizzes you)
- Researching a topic for a course or assignment
- Planning a budget, a trip, or an event
- Getting unstuck creatively — ideas for projects, gifts, side hustles

**Activity:** Choose one real task from their own life and complete it using Gemini

---

### Module 4 — "Being smart with AI"
**Goal:** Build healthy scepticism without making AI feel scary or off-limits.

**Content:**
- Gemini sometimes makes things up — this is called a "hallucination"
- How to fact-check Gemini's answers
- What never to share with it — passwords, bank details, personal data
- AI can have biases — it reflects the data it was trained on
- You are always in charge — AI is a tool, not a decision-maker

**Activity:** "Catch the mistake" — a short exercise where Gemini says something wrong and the learner has to spot it

---

## 5. Website Design

### Visual Feel
- Bold, energetic, non-corporate
- Bright accent colours — drawn from Sporting Chance's brand (orange/green palette)
- Each module has its own colour theme for instant orientation
- Large, readable typography
- Plenty of white space — no walls of text
- Content broken into cards, short paragraphs, and simple illustrations

### Page Layout (consistent across all modules)
1. **Header** — module number, title, estimated time (e.g. "~15 mins")
2. **Progress bar** — shows overall course progress
3. **Content sections** — alternating text and visual cards, short and punchy
4. **Try it yourself** — highlighted activity box with numbered steps
5. **What's next** — teaser for the next module + large "Continue" button

### Navigation
- Home page: 4 module cards with a progress/unlock indicator
- Module 1 always accessible; others unlock sequentially via browser localStorage
- Back/forward arrows on every module page
- Fully mobile-responsive — large tap targets, readable on small screens

### Technical Build
- Pure HTML, CSS, JavaScript — no frameworks, no dependencies
- Progress stored in browser `localStorage` — no login, no backend required
- Deployable as a static site: GitHub Pages, Netlify, or embedded in Sporting Chance's existing website
- Lightweight and fast — works on low-spec devices and slower connections

---

## 6. ICM Workspace Structure

The build uses ICM (Interpretable Context Methodology) as the production pipeline.

```
03_AI_education/
  CLAUDE.md                        # workspace identity and stage map
  CONTEXT.md                       # routing: which stage handles what
  _config/
    voice.md                       # tone, language rules, banned jargon
    audience.md                    # who the learners are, SEN considerations
    brand.md                       # Sporting Chance colours, logo rules
  stages/
    01_content/
      CONTEXT.md                   # write all module content (text, examples, activities)
      output/
        module-1.md
        module-2.md
        module-3.md
        module-4.md
    02_structure/
      CONTEXT.md                   # turn content into HTML page structure
      output/
        index.html
        module-1.html
        module-2.html
        module-3.html
        module-4.html
    03_design/
      CONTEXT.md                   # apply CSS styling and visual design
      references/
        brand.md
      output/
        styles.css
    04_interactivity/
      CONTEXT.md                   # add JS: progress tracking, quizzes, activities
      output/
        script.js
    05_review/
      CONTEXT.md                   # final consistency and quality check
      output/
        review-notes.md
  scripts/
    validate-links.md              # check all internal links and navigation work
  setup/
    questionnaire.md               # brand colours, logo file, any content preferences
```

---

## 7. Success Criteria

- A young person with no prior AI knowledge can complete all 4 modules in one sitting
- Every module has at least one hands-on activity using real Gemini
- No module exceeds 20 minutes at a comfortable reading pace
- The site loads and works correctly on a mobile phone
- Plain English throughout — no unexplained technical terms
- Sporting Chance staff can share a single URL with any learner

---

## 8. Out of Scope

- Staff / mentor track (may be a future phase)
- User accounts or login
- Progress synced across devices
- Video content (may be added later)
- Integration with Sporting Chance's existing website CMS (static site first)
