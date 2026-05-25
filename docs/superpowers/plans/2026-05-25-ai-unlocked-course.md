# AI Unlocked — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a 4-module static website teaching young people at Sporting Chance Project how to use Google Gemini confidently and safely.

**Architecture:** Pure HTML/CSS/JS static site — one page per module. Progress tracked in `localStorage` (no login, no backend). ICM config files define voice, audience, and brand rules used during content writing.

**Tech Stack:** HTML5, CSS3 (custom properties, flexbox, grid), vanilla JavaScript (ES6+), localStorage API. No frameworks, no build tools, no dependencies.

---

## File Map

```
03_AI_education/
  index.html                          # Home — 4 module cards with progress indicators
  module-1.html                       # What even is AI?
  module-2.html                       # Your first conversation
  module-3.html                       # Gemini helps me
  module-4.html                       # Being smart with AI
  styles.css                          # All styles — base, layout, components, module themes
  script.js                           # Progress tracking + quiz + activity components
  _config/
    voice.md                          # Tone rules for content writing
    audience.md                       # Who the learners are
    brand.md                          # Colours, logo, visual rules
  stages/
    01_content/
      CONTEXT.md                      # ICM stage contract
      output/
        module-1.md                   # Module 1 content source
        module-2.md                   # Module 2 content source
        module-3.md                   # Module 3 content source
        module-4.md                   # Module 4 content source
    02_structure/
      CONTEXT.md
    03_design/
      CONTEXT.md
    04_interactivity/
      CONTEXT.md
    05_review/
      CONTEXT.md
  setup/
    questionnaire.md
  CLAUDE.md                           # ICM workspace identity
  CONTEXT.md                          # ICM routing table
```

---

## Task 1: ICM Workspace Setup

**Files:**
- Create: `CLAUDE.md`
- Create: `CONTEXT.md`
- Create: `_config/voice.md`
- Create: `_config/audience.md`
- Create: `_config/brand.md`
- Create: `setup/questionnaire.md`
- Create: `stages/01_content/CONTEXT.md`
- Create: `stages/02_structure/CONTEXT.md`
- Create: `stages/03_design/CONTEXT.md`
- Create: `stages/04_interactivity/CONTEXT.md`
- Create: `stages/05_review/CONTEXT.md`

- [ ] **Step 1: Create CLAUDE.md**

```markdown
# AI Unlocked — ICM Workspace

This workspace produces a 4-module AI education website for young people at Sporting Chance Project.

## What this workspace builds
A static website (HTML/CSS/JS) teaching learners how to use Google Gemini. No backend. No login. Works on any device.

## Stage map
- 01_content   — Write module content (text, examples, activities) as markdown
- 02_structure — Turn content into HTML page shells
- 03_design    — Apply CSS: brand colours, typography, layout, mobile-first
- 04_interactivity — Add JS: progress tracking, quizzes, activity components
- 05_review    — Final QA: consistency, links, mobile check, plain English audit

## Where things live
- _config/     — Shared reference (voice, audience, brand) — stable across runs
- stages/NN_*/output/ — Stage deliverables — reviewed by human before next stage runs
- index.html + module-*.html + styles.css + script.js — Final site files in root

## Run order
Configure _config/ once. Then: stage 01 → review → stage 02 → review → ... → stage 05.
```

- [ ] **Step 2: Create CONTEXT.md (routing table)**

```markdown
# AI Unlocked — Routing

| Intent | Stage |
|--------|-------|
| Write or edit module text, examples, activities | 01_content |
| Build or update HTML page structure | 02_structure |
| Change colours, fonts, layout, spacing | 03_design |
| Add or fix progress tracking, quizzes, JS behaviour | 04_interactivity |
| QA, link checking, consistency, final polish | 05_review |

## Shared resources
- _config/voice.md — tone rules, banned phrases
- _config/audience.md — who the learners are
- _config/brand.md — colours, logo, visual rules
```

- [ ] **Step 3: Create `_config/voice.md`**

```markdown
# Voice Guide

## Tone
Warm, direct, and honest. Like a knowledgeable mate explaining something over a coffee.
Not a textbook. Not a corporate training manual.

## Rules
- Short sentences. One idea per sentence.
- Plain English. If a word has a simpler version, use it.
- No jargon without explanation. "Prompt" must be explained the first time it appears.
- Second person always. "You" not "learners" or "students" or "users."
- Active voice. "Gemini writes the text" not "the text is written by Gemini."
- Use contractions freely. "It's", "you're", "don't".

## Examples from real life
Draw from: jobs, sport, music, social media, money, travel, cooking, gaming.
Avoid: abstract business scenarios, academic examples, anything that assumes a desk job.

## Banned phrases
- "Leverage" (say "use")
- "Utilise" (say "use")
- "In conclusion" (just end)
- "Artificial intelligence" in full every time (use "AI" after first mention)
- "As an AI language model"
- Any sentence starting with "It is important to note that"
```

- [ ] **Step 4: Create `_config/audience.md`**

```markdown
# Audience Guide

## Who they are
Young people (14–25) served by Sporting Chance Project. Many have:
- Special Educational Needs (SEN)
- Low confidence with formal education
- Limited or inconsistent experience with technology
- Strong practical skills but may disengage from text-heavy content

## What they respond to
- Short bursts of content (under 5 minutes per section)
- Real-life examples from jobs, money, social media, sport
- Doing things, not just reading about them
- Being treated like capable adults
- Quick wins — feeling like they "got it"

## What to avoid
- Long paragraphs
- Passive voice
- Academic framing ("in this module you will learn...")
- Assuming prior knowledge of tech terms
- Condescending encouragement ("great job!")

## Device assumption
Many learners will be on a mobile phone. Design and write for mobile first.
```

- [ ] **Step 5: Create `_config/brand.md`**

```markdown
# Brand Guide

## Organisation
Sporting Chance Project — sportingchanceproject.co.uk

## Colour palette
- Primary orange:  #F97316
- Primary green:   #22C55E
- Module 1 blue:   #3B82F6
- Module 2 orange: #F97316
- Module 3 green:  #22C55E
- Module 4 purple: #A855F7
- Dark text:       #1E1B4B
- Light grey bg:   #F8FAFC
- White:           #FFFFFF

## Typography
System font stack — no external dependencies:
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif

Heading sizes: 2rem (h1), 1.5rem (h2), 1.25rem (h3)
Body size: 1.1rem (slightly larger than default for readability)
Line height: 1.7

## Logo
Text-based wordmark: "AI Unlocked" in bold, primary orange.
No image file dependency at launch.

## Feel
Bold, energetic, non-corporate. Plenty of white space. Card-based layout.
Each module has its own accent colour. Large tap targets on mobile (min 48px).
```

- [ ] **Step 6: Create stage CONTEXT.md files**

`stages/01_content/CONTEXT.md`:
```markdown
# Stage 01: Content

## Inputs
- Layer 3 (reference): ../../_config/voice.md — all sections
- Layer 3 (reference): ../../_config/audience.md — all sections

## Process
Write the full text content for all 4 modules as markdown files.
Each file must include: section headings, body text, examples, and a clearly marked activity.
Follow voice.md rules strictly. No jargon without explanation.
Write for a mobile screen — short paragraphs, frequent headings.

## Outputs
- module-1.md -> output/
- module-2.md -> output/
- module-3.md -> output/
- module-4.md -> output/
```

`stages/02_structure/CONTEXT.md`:
```markdown
# Stage 02: Structure

## Inputs
- Layer 4 (working): ../01_content/output/module-1.md
- Layer 4 (working): ../01_content/output/module-2.md
- Layer 4 (working): ../01_content/output/module-3.md
- Layer 4 (working): ../01_content/output/module-4.md

## Process
Turn each markdown file into an HTML page using the standard module template.
Produce index.html (home page) and module-1.html through module-4.html.
Use semantic HTML5 elements. Include data attributes needed for JS (data-module, data-quiz).

## Outputs
- index.html -> ../../ (root)
- module-1.html -> ../../ (root)
- module-2.html -> ../../ (root)
- module-3.html -> ../../ (root)
- module-4.html -> ../../ (root)
```

`stages/03_design/CONTEXT.md`:
```markdown
# Stage 03: Design

## Inputs
- Layer 3 (reference): ../../_config/brand.md — all sections

## Process
Write styles.css. Mobile-first. Use CSS custom properties for colours.
Cover: reset, typography, layout, cards, progress bar, buttons, quiz, activities, module themes.

## Outputs
- styles.css -> ../../ (root)
```

`stages/04_interactivity/CONTEXT.md`:
```markdown
# Stage 04: Interactivity

## Inputs
- Layer 4 (working): ../../index.html — review data attributes and IDs used
- Layer 4 (working): ../../module-1.html — review quiz and activity HTML structure

## Process
Write script.js. Cover: progress tracking (localStorage), quiz component, activity handlers.
All functions must be pure where possible for testability.

## Outputs
- script.js -> ../../ (root)
```

`stages/05_review/CONTEXT.md`:
```markdown
# Stage 05: Review

## Inputs
- Layer 4 (working): ../../index.html
- Layer 4 (working): ../../module-1.html through module-4.html
- Layer 4 (working): ../../styles.css
- Layer 4 (working): ../../script.js
- Layer 3 (reference): ../../_config/voice.md — banned phrases section
- Layer 3 (reference): ../../_config/audience.md — what to avoid section

## Process
Check: all internal links work, progress tracking saves and loads correctly,
quizzes score correctly, mobile layout has no overflow, no banned phrases in text.

## Verify
- Check every internal link (href) resolves to a real file.
- Check module-4.html completion triggers a congratulations state.
- Check voice.md banned phrases do not appear in any HTML file.

## Outputs
- review-notes.md -> output/
```

- [ ] **Step 7: Create `setup/questionnaire.md`**

```markdown
# Setup Questionnaire

Answer these once when configuring the workspace.

1. What is the organisation's primary colour (if different from #F97316 orange)?
2. Is there a logo file to include? If yes, provide the file path.
3. Are there any topics that must be avoided for safeguarding reasons?
4. Should the course be hosted at a specific URL or embedded in an existing website?
5. Which Google account type do the learners use — personal Gmail or Google Workspace?
```

- [ ] **Step 8: Commit**

```bash
git add CLAUDE.md CONTEXT.md _config/ stages/ setup/
git commit -m "feat: add ICM workspace config and stage contracts"
```

---

## Task 2: Module Content Files

**Files:**
- Create: `stages/01_content/output/module-1.md`
- Create: `stages/01_content/output/module-2.md`
- Create: `stages/01_content/output/module-3.md`
- Create: `stages/01_content/output/module-4.md`

- [ ] **Step 1: Write `stages/01_content/output/module-1.md`**

```markdown
# Module 1: What even is AI?

**Time:** ~15 mins | **Module:** 1 of 4

---

## You already use AI every day

You don't need to be a tech person to use AI. You're probably already using it without realising.

- **Spotify** — suggesting songs you didn't ask for, but somehow you love them
- **TikTok** — your For You page knows what you're into better than your mates do
- **Autocorrect** — trying (badly sometimes) to fix your spelling as you type
- **Google Maps** — rerouting you when there's traffic ahead
- **Netflix** — "Because you watched..." recommendations

All of these use AI. They learn from what you and millions of other people do, and then make predictions.

---

## So what IS AI?

AI stands for Artificial Intelligence. Sounds complicated. It's not really.

Think of it like this: AI is software that learns from examples instead of following a fixed set of rules.

A normal calculator follows rules: press 2 + 2, it always says 4. It doesn't get better over time.

AI is different. It looks at millions of examples — texts, images, conversations — and learns patterns from them. That's how it gets good at things like answering questions, writing text, or recognising faces in photos.

It's not magic. It's pattern recognition at a massive scale.

---

## Meet Google Gemini

Gemini is Google's AI assistant. Think of it like a very well-read chat partner who never gets tired of your questions.

**You can access it at:** gemini.google.com — or download the Gemini app on your phone.

It's free to use with a Google account. If you've got Gmail, you've already got access.

You can type questions to it, have it write things for you, help you plan, explain things you don't understand, and a whole lot more.

---

## What AI can't do

Before we go further — let's be real about what Gemini can't do.

- It **makes things up** sometimes. This is called a "hallucination." It sounds confident even when it's wrong. You'll learn how to deal with this in Module 4.
- It **doesn't know you**. It doesn't remember your name, your situation, or your previous conversations (unless you tell it in the same chat).
- It **isn't a person**. It doesn't have feelings, opinions, or lived experience. It's processing patterns in text.
- It **can be biased**. It was trained on data that reflects the real world — including the unfair bits.

Knowing this makes you a smarter user — not a worse one.

---

## 🎯 Activity: Spot the AI

Five everyday things. Which ones use AI? Take a guess before checking.

**Question 1:** Spotify recommending songs based on what you've been listening to
- A) Uses AI
- B) Does not use AI

**Question 2:** A calculator working out 15% of £85
- A) Uses AI
- B) Does not use AI

**Question 3:** TikTok deciding which videos appear on your For You page
- A) Uses AI
- B) Does not use AI

**Question 4:** Your phone's autocorrect changing "ducking" to something else
- A) Uses AI
- B) Does not use AI

**Question 5:** A light switch turning on when you press it
- A) Uses AI
- B) Does not use AI

**Answers:** 1-A, 2-B, 3-A, 4-A, 5-B
```

- [ ] **Step 2: Write `stages/01_content/output/module-2.md`**

```markdown
# Module 2: Your first conversation

**Time:** ~15 mins | **Module:** 2 of 4

---

## Opening Gemini

Right — let's actually use it.

**On a computer:** Go to gemini.google.com. Sign in with your Google account.

**On your phone:** Search "Gemini" in the App Store or Google Play. Download and sign in.

Once you're in, you'll see a chat box at the bottom. That's where you type.

---

## What's a prompt?

A prompt is just a message you send to Gemini. That's it.

Think of it like texting a friend who's really good at things. You tell them what you need, they respond.

There's no special language. No commands to learn. Just type what you want — in plain English, the way you'd say it out loud.

---

## Vague prompts vs good prompts

Here's where most people go wrong with AI. They ask something vague and get a vague answer back.

**Vague:** "Help me"
**Gemini thinks:** Help you with what? It'll give you a generic response about what it can do.

**Better:** "Help me write a text to my manager asking for next Friday off"
**Gemini:** Writes you an actual message you can copy and send.

The more context you give, the more useful the answer.

---

## Side-by-side examples

| Vague prompt | Better prompt |
|---|---|
| "Write a CV" | "Write a CV for a 19-year-old who has worked in retail and wants a job in construction. No degree." |
| "Tell me about jobs" | "What jobs can I get with a Level 2 construction qualification in the UK?" |
| "Help me with money" | "I earn £1,200 a month and pay £400 rent. Help me make a simple monthly budget." |
| "Write something for Instagram" | "Write a funny Instagram caption for a photo of me at the gym. Keep it short." |

See the difference? You're not asking for less — you're being more specific about what you actually need.

---

## 🎯 Activity: Try these three prompts

Open Gemini and paste in each of these. See what comes back.

**Prompt 1 (fun):**
"Tell me three surprising facts about [pick a topic you're into — football, gaming, music, anything]."

**Prompt 2 (useful):**
"Write a short text message to a manager explaining that I'm going to be 10 minutes late to work because of a delayed bus."

**Prompt 3 (creative):**
"Give me five ideas for things I could make or sell to earn extra money, if I'm good with my hands."

After each one — did it give you something useful? If not, try adding more detail to the prompt and run it again.
```

- [ ] **Step 3: Write `stages/01_content/output/module-3.md`**

```markdown
# Module 3: Gemini helps me

**Time:** ~18 mins | **Module:** 3 of 4

---

## This is where it gets useful

Gemini isn't just for fun. Once you know how to prompt it well, it becomes a proper tool for real-life tasks.

This module shows you five ways to use it that might actually help you right now.

---

## 1. Writing or improving your CV

Most people hate writing their CV. Gemini can do the heavy lifting.

**Try this prompt:**
"I'm applying for a job as a warehouse operative. I've worked at Tesco for 8 months and I volunteer at a local football club on weekends. Can you write a CV for me using this information?"

Gemini will give you a full CV draft. Read it through. Change anything that doesn't sound like you. Add your real details.

**Pro tip:** You can also paste in a job advert and ask: "Read this job description and tell me what skills I should highlight in my CV for this role."

---

## 2. Preparing for a job interview

Gemini can quiz you before an interview so you don't go in cold.

**Try this prompt:**
"I have an interview for a retail assistant job at Next. Ask me five common interview questions one at a time, then give me feedback on my answers."

It'll ask you questions. Type your answers. It'll tell you what was good and what you could improve.

This is basically free interview coaching, available any time.

---

## 3. Researching something you don't understand

Whether it's for a course, a qualification, or just something you're curious about — Gemini explains things clearly.

**Try this prompt:**
"Explain how VAT works in the UK, like I'm hearing about it for the first time."

Or:
"I'm starting a City & Guilds Level 2 in Bricklaying. What topics will I need to understand?"

If the explanation is too complicated, just reply: "Explain that more simply." It'll try again.

---

## 4. Planning something

Events, trips, budgets — Gemini is good at taking a jumble of information and turning it into a plan.

**Try this prompt:**
"I want to go to Manchester for a weekend with two friends. We have about £150 each. Help me plan it — travel, where to stay, what to do."

Or:
"I get paid £900 a month. My rent is £350 and my phone is £25. Help me work out a simple weekly budget for food, travel, and savings."

---

## 5. Getting unstuck creatively

Stuck on an idea? Gemini's good at generating options quickly.

**Try this prompt:**
"I want to start a small side hustle selling things. I'm good with my hands and enjoy working outdoors. Give me five realistic ideas."

Or:
"I need to write a short speech for my mate's birthday party. He loves football and always makes everyone laugh. Help me write something funny but warm."

---

## 🎯 Activity: Your turn

Pick one real task from your life right now — something you actually need to do.

It could be:
- A message you need to send
- A job or course you want to apply for
- Something you need to plan or figure out
- An idea you've been thinking about

Open Gemini. Write a prompt for it. If the first answer isn't quite right, tell Gemini what to change. Keep going until you get something genuinely useful.

This is the skill: not just asking once, but refining until it works.
```

- [ ] **Step 4: Write `stages/01_content/output/module-4.md`**

```markdown
# Module 4: Being smart with AI

**Time:** ~15 mins | **Module:** 4 of 4

---

## Gemini isn't always right

Here's the most important thing you'll learn in this course: **Gemini makes things up.**

Not all the time. Not on purpose. But it does.

This is called a "hallucination." AI systems sometimes generate text that sounds completely confident and completely plausible — but is factually wrong. Dates, names, statistics, legal facts, medical advice — all of these can come out wrong.

This isn't a reason to not use AI. It's a reason to use it smartly.

---

## How to fact-check what Gemini tells you

**Rule 1: Don't trust it for important facts without checking.**
If Gemini tells you something about a law, a health issue, a specific statistic, or a historical date — search for it separately on a reliable website.

**Rule 2: Ask it for sources.**
Type: "Where did you get that information? Can you give me a source?"
Sometimes it'll point you to real sources. Sometimes it'll admit it's not certain. Both are useful.

**Rule 3: If it matters, verify it.**
Using Gemini to draft a caption? You probably don't need to fact-check it.
Using Gemini to understand your employment rights? Check the gov.uk website too.

---

## What NOT to share with Gemini

Gemini processes everything you type. Don't type:

- **Passwords** — ever, for any reason
- **Bank details** — card numbers, sort codes, account numbers
- **Your NHS number or medical records**
- **Other people's personal information** — especially photos or details about someone who hasn't given permission
- **Sensitive work information** — if you have a job, don't paste private company data

General rule: if you wouldn't post it publicly on social media, don't type it into Gemini.

---

## AI can have biases

Gemini was trained on text from the internet. The internet reflects the real world — and the real world isn't always fair.

This means Gemini can sometimes:
- Give advice that assumes everyone has the same background or resources
- Describe certain jobs or roles using gender or cultural stereotypes
- Handle topics about race, disability, or identity in ways that feel off

If Gemini says something that feels wrong or unfair, you can push back: "That doesn't seem right — can you look at that differently?"

You're not stuck with its first answer.

---

## You're always in charge

AI is a tool. Like a calculator, like a search engine, like a sat nav.

A sat nav suggests a route. You decide whether to take it. If it tries to send you down a road that doesn't exist, you don't drive off a cliff — you use your judgment.

Same with Gemini. It gives you options, drafts, ideas, plans. You decide what to use, what to change, and what to ignore.

The skill isn't just knowing how to use AI. It's knowing when to question it.

---

## 🎯 Activity: Catch the mistake

Gemini wrote this paragraph. One thing in it is wrong. Can you spot it?

> "The Eiffel Tower is located in Paris, France. It was built in 1901 by engineer Gustave Eiffel and stands approximately 250 metres tall. It is one of the most visited monuments in the world, attracting around 7 million visitors per year."

Read it carefully. What doesn't seem right?

**Tip:** If you're not sure, open Gemini and ask it to fact-check the paragraph. See if it catches its own mistake.

**Answer:** The Eiffel Tower was completed in 1889, not 1901 — and it stands 330 metres tall, not 250 metres.

---

## You've finished AI Unlocked 🎉

You know what AI is, how to talk to Gemini, how to use it for real tasks, and how to use it safely.

That puts you ahead of most people.

The best way to keep getting better: keep using it. Try new prompts. Push back when it gets things wrong. Use it for real things in your life.

You've got this.
```

- [ ] **Step 5: Commit**

```bash
git add stages/01_content/output/
git commit -m "feat: add all four module content files"
```

---

## Task 3: Home Page (index.html)

**Files:**
- Create: `index.html`

- [ ] **Step 1: Write `index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AI Unlocked — Learn AI with Google Gemini</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

  <header class="site-header">
    <div class="container">
      <div class="logo">AI Unlocked</div>
      <p class="tagline">Learn how to use AI — in plain English, at your own pace.</p>
      <p class="partner">A <strong>Sporting Chance Project</strong> course</p>
    </div>
  </header>

  <main class="container">

    <section class="intro">
      <h2>4 short modules. Zero jargon. Real skills.</h2>
      <p>You don't need to be a tech person to use AI. By the end of this course you'll know how to use Google Gemini to write CVs, prepare for interviews, research anything, and get things done — all from your phone.</p>
    </section>

    <section class="modules-grid" aria-label="Course modules">

      <article class="module-card module-card--1" data-module="1">
        <div class="module-card__header">
          <span class="module-number">01</span>
          <span class="module-time">~15 mins</span>
        </div>
        <h3 class="module-card__title">What even is AI?</h3>
        <p class="module-card__desc">Find out where AI already exists in your life — and what Google Gemini actually is.</p>
        <div class="module-card__footer">
          <span class="module-status" data-status-module="1">Not started</span>
          <a href="module-1.html" class="btn btn--primary">Start →</a>
        </div>
      </article>

      <article class="module-card module-card--2" data-module="2">
        <div class="module-card__header">
          <span class="module-number">02</span>
          <span class="module-time">~15 mins</span>
        </div>
        <h3 class="module-card__title">Your first conversation</h3>
        <p class="module-card__desc">Open Gemini and send your first prompt. Learn what makes a good prompt vs a vague one.</p>
        <div class="module-card__footer">
          <span class="module-status" data-status-module="2">Not started</span>
          <a href="module-2.html" class="btn btn--primary">Start →</a>
        </div>
      </article>

      <article class="module-card module-card--3" data-module="3">
        <div class="module-card__header">
          <span class="module-number">03</span>
          <span class="module-time">~18 mins</span>
        </div>
        <h3 class="module-card__title">Gemini helps me</h3>
        <p class="module-card__desc">Use Gemini for CVs, job interviews, research, budgeting, and creative ideas.</p>
        <div class="module-card__footer">
          <span class="module-status" data-status-module="3">Not started</span>
          <a href="module-3.html" class="btn btn--primary">Start →</a>
        </div>
      </article>

      <article class="module-card module-card--4" data-module="4">
        <div class="module-card__header">
          <span class="module-number">04</span>
          <span class="module-time">~15 mins</span>
        </div>
        <h3 class="module-card__title">Being smart with AI</h3>
        <p class="module-card__desc">When Gemini gets things wrong, what not to share, and why you're always in control.</p>
        <div class="module-card__footer">
          <span class="module-status" data-status-module="4">Not started</span>
          <a href="module-4.html" class="btn btn--primary">Start →</a>
        </div>
      </article>

    </section>

  </main>

  <footer class="site-footer">
    <div class="container">
      <p>Made by <a href="https://www.sportingchanceproject.co.uk" target="_blank" rel="noopener">Sporting Chance Project</a></p>
    </div>
  </footer>

  <script src="script.js"></script>

</body>
</html>
```

- [ ] **Step 2: Verify it opens without errors**

Open `index.html` in a browser. Expected: page loads, 4 module cards visible, no console errors (styles.css and script.js 404s are expected at this stage — those files don't exist yet).

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add home page with 4 module cards"
```

---

## Task 4: Module HTML Pages

**Files:**
- Create: `module-1.html`
- Create: `module-2.html`
- Create: `module-3.html`
- Create: `module-4.html`

- [ ] **Step 1: Write `module-1.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Module 1: What even is AI? | AI Unlocked</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body data-module="1">

  <nav class="module-nav">
    <div class="container">
      <a href="index.html" class="nav-back">← All modules</a>
      <div class="progress-bar" role="progressbar" aria-valuenow="25" aria-valuemin="0" aria-valuemax="100">
        <div class="progress-fill" style="width: 25%"></div>
      </div>
      <span class="progress-label">1 of 4</span>
    </div>
  </nav>

  <header class="module-header module-header--1">
    <div class="container">
      <span class="module-badge">Module 01</span>
      <span class="time-badge">~15 mins</span>
      <h1>What even is AI?</h1>
      <p class="module-intro">You don't need to be a tech person. You're probably already using AI every day.</p>
    </div>
  </header>

  <main class="module-content container">

    <section class="content-section">
      <h2>You already use AI every day</h2>
      <p>You don't need to be a tech person to use AI. You're probably already using it without realising.</p>
      <ul class="examples-list">
        <li><strong>Spotify</strong> — suggesting songs you didn't ask for, but somehow you love them</li>
        <li><strong>TikTok</strong> — your For You page knows what you're into better than your mates do</li>
        <li><strong>Autocorrect</strong> — trying (badly sometimes) to fix your spelling as you type</li>
        <li><strong>Google Maps</strong> — rerouting you when there's traffic ahead</li>
        <li><strong>Netflix</strong> — "Because you watched..." recommendations</li>
      </ul>
      <p>All of these use AI. They learn from what you and millions of other people do, and then make predictions.</p>
    </section>

    <section class="content-section">
      <h2>So what IS AI?</h2>
      <p>AI stands for Artificial Intelligence. Sounds complicated. It's not really.</p>
      <div class="callout">
        <p>Think of it like this: AI is software that learns from examples instead of following a fixed set of rules.</p>
      </div>
      <p>A normal calculator follows rules: press 2 + 2, it always says 4. It doesn't get better over time.</p>
      <p>AI is different. It looks at millions of examples — texts, images, conversations — and learns patterns from them. That's how it gets good at things like answering questions or writing text.</p>
      <p>It's not magic. It's pattern recognition at a massive scale.</p>
    </section>

    <section class="content-section">
      <h2>Meet Google Gemini</h2>
      <p>Gemini is Google's AI assistant. Think of it like a very well-read chat partner who never gets tired of your questions.</p>
      <div class="callout callout--action">
        <p><strong>Access it at:</strong> <a href="https://gemini.google.com" target="_blank" rel="noopener">gemini.google.com</a> — or download the Gemini app on your phone.</p>
        <p>It's free with a Google account. If you've got Gmail, you've already got access.</p>
      </div>
    </section>

    <section class="content-section">
      <h2>What AI can't do</h2>
      <p>Before we go further — let's be real about what Gemini can't do.</p>
      <ul class="cant-list">
        <li><strong>It makes things up sometimes.</strong> This is called a "hallucination." You'll learn how to deal with this in Module 4.</li>
        <li><strong>It doesn't know you.</strong> It doesn't remember your name or previous conversations unless you tell it in the same chat.</li>
        <li><strong>It isn't a person.</strong> It doesn't have feelings, opinions, or lived experience.</li>
        <li><strong>It can be biased.</strong> It was trained on real-world data — including the unfair bits.</li>
      </ul>
      <p>Knowing this makes you a smarter user — not a worse one.</p>
    </section>

    <section class="activity-section" id="module-1-activity">
      <h2>🎯 Spot the AI</h2>
      <p>Five everyday things. Which ones use AI? Take a guess before checking.</p>

      <div class="quiz" data-quiz="module1">
        <div class="quiz-questions" id="quiz-module1"></div>
        <button class="btn btn--primary btn--full" id="quiz-module1-submit" disabled>Check my answers</button>
        <div class="quiz-result" id="quiz-module1-result" hidden></div>
      </div>
    </section>

  </main>

  <footer class="module-footer">
    <div class="container">
      <div class="module-complete">
        <button class="btn btn--success btn--full" id="complete-module" data-module="1">
          Mark as complete ✓
        </button>
      </div>
      <div class="next-module">
        <p class="next-label">Next up</p>
        <h3>Module 2: Your first conversation</h3>
        <a href="module-2.html" class="btn btn--primary">Continue →</a>
      </div>
    </div>
  </footer>

  <script src="script.js"></script>

</body>
</html>
```

- [ ] **Step 2: Write `module-2.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Module 2: Your first conversation | AI Unlocked</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body data-module="2">

  <nav class="module-nav">
    <div class="container">
      <a href="index.html" class="nav-back">← All modules</a>
      <div class="progress-bar" role="progressbar" aria-valuenow="50" aria-valuemin="0" aria-valuemax="100">
        <div class="progress-fill" style="width: 50%"></div>
      </div>
      <span class="progress-label">2 of 4</span>
    </div>
  </nav>

  <header class="module-header module-header--2">
    <div class="container">
      <span class="module-badge">Module 02</span>
      <span class="time-badge">~15 mins</span>
      <h1>Your first conversation</h1>
      <p class="module-intro">Let's actually open Gemini and send your first message.</p>
    </div>
  </header>

  <main class="module-content container">

    <section class="content-section">
      <h2>Opening Gemini</h2>
      <p>Right — let's actually use it.</p>
      <div class="steps-list">
        <div class="step"><span class="step-num">1</span><p><strong>On a computer:</strong> Go to <a href="https://gemini.google.com" target="_blank" rel="noopener">gemini.google.com</a> and sign in with your Google account.</p></div>
        <div class="step"><span class="step-num">2</span><p><strong>On your phone:</strong> Search "Gemini" in the App Store or Google Play. Download and sign in.</p></div>
        <div class="step"><span class="step-num">3</span><p>Once you're in, you'll see a chat box at the bottom. That's where you type.</p></div>
      </div>
    </section>

    <section class="content-section">
      <h2>What's a prompt?</h2>
      <p>A prompt is just a message you send to Gemini. That's it.</p>
      <div class="callout">
        <p>Think of it like texting a friend who's really good at things. You tell them what you need, they respond. No special language. No commands to learn.</p>
      </div>
    </section>

    <section class="content-section">
      <h2>Vague prompts vs good prompts</h2>
      <p>Here's where most people go wrong. They ask something vague and get a vague answer back.</p>
      <div class="comparison-cards">
        <div class="comparison-card comparison-card--bad">
          <p class="comparison-label">❌ Vague</p>
          <p class="comparison-prompt">"Help me"</p>
          <p class="comparison-result">Gemini doesn't know what to help with. Generic response.</p>
        </div>
        <div class="comparison-card comparison-card--good">
          <p class="comparison-label">✅ Better</p>
          <p class="comparison-prompt">"Help me write a text to my manager asking for next Friday off"</p>
          <p class="comparison-result">Gemini writes you an actual message you can copy and send.</p>
        </div>
      </div>
      <p>The more context you give, the more useful the answer.</p>
    </section>

    <section class="content-section">
      <h2>More examples</h2>
      <div class="comparison-table">
        <div class="comparison-row">
          <div class="col-bad"><span class="label">❌</span> "Write a CV"</div>
          <div class="col-good"><span class="label">✅</span> "Write a CV for a 19-year-old who has worked in retail and wants a job in construction. No degree."</div>
        </div>
        <div class="comparison-row">
          <div class="col-bad"><span class="label">❌</span> "Tell me about jobs"</div>
          <div class="col-good"><span class="label">✅</span> "What jobs can I get with a Level 2 construction qualification in the UK?"</div>
        </div>
        <div class="comparison-row">
          <div class="col-bad"><span class="label">❌</span> "Help me with money"</div>
          <div class="col-good"><span class="label">✅</span> "I earn £1,200 a month and pay £400 rent. Help me make a simple monthly budget."</div>
        </div>
      </div>
    </section>

    <section class="activity-section" id="module-2-activity">
      <h2>🎯 Try these three prompts</h2>
      <p>Open Gemini and paste in each of these. See what comes back.</p>
      <div class="prompt-cards">
        <div class="prompt-card">
          <p class="prompt-card__label">Fun</p>
          <p class="prompt-card__text">"Tell me three surprising facts about [pick a topic you're into — football, gaming, music, anything]."</p>
          <button class="btn btn--copy" data-copy="Tell me three surprising facts about [pick a topic you're into — football, gaming, music, anything].">Copy prompt</button>
        </div>
        <div class="prompt-card">
          <p class="prompt-card__label">Useful</p>
          <p class="prompt-card__text">"Write a short text message to a manager explaining that I'm going to be 10 minutes late to work because of a delayed bus."</p>
          <button class="btn btn--copy" data-copy="Write a short text message to a manager explaining that I'm going to be 10 minutes late to work because of a delayed bus.">Copy prompt</button>
        </div>
        <div class="prompt-card">
          <p class="prompt-card__label">Creative</p>
          <p class="prompt-card__text">"Give me five ideas for things I could make or sell to earn extra money, if I'm good with my hands."</p>
          <button class="btn btn--copy" data-copy="Give me five ideas for things I could make or sell to earn extra money, if I'm good with my hands.">Copy prompt</button>
        </div>
      </div>
    </section>

  </main>

  <footer class="module-footer">
    <div class="container">
      <div class="module-complete">
        <button class="btn btn--success btn--full" id="complete-module" data-module="2">
          Mark as complete ✓
        </button>
      </div>
      <div class="next-module">
        <p class="next-label">Next up</p>
        <h3>Module 3: Gemini helps me</h3>
        <a href="module-3.html" class="btn btn--primary">Continue →</a>
      </div>
    </div>
  </footer>

  <script src="script.js"></script>

</body>
</html>
```

- [ ] **Step 3: Write `module-3.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Module 3: Gemini helps me | AI Unlocked</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body data-module="3">

  <nav class="module-nav">
    <div class="container">
      <a href="index.html" class="nav-back">← All modules</a>
      <div class="progress-bar" role="progressbar" aria-valuenow="75" aria-valuemin="0" aria-valuemax="100">
        <div class="progress-fill" style="width: 75%"></div>
      </div>
      <span class="progress-label">3 of 4</span>
    </div>
  </nav>

  <header class="module-header module-header--3">
    <div class="container">
      <span class="module-badge">Module 03</span>
      <span class="time-badge">~18 mins</span>
      <h1>Gemini helps me</h1>
      <p class="module-intro">Real tasks. Real uses. Things that might actually help you right now.</p>
    </div>
  </header>

  <main class="module-content container">

    <section class="content-section">
      <h2>1. Writing or improving your CV</h2>
      <p>Most people hate writing their CV. Gemini can do the heavy lifting.</p>
      <div class="callout callout--action">
        <p><strong>Try this prompt:</strong></p>
        <p>"I'm applying for a job as a warehouse operative. I've worked at Tesco for 8 months and I volunteer at a local football club on weekends. Can you write a CV for me using this information?"</p>
        <button class="btn btn--copy" data-copy="I'm applying for a job as a warehouse operative. I've worked at Tesco for 8 months and I volunteer at a local football club on weekends. Can you write a CV for me using this information?">Copy prompt</button>
      </div>
      <p><strong>Pro tip:</strong> Paste in a job advert and ask: "Read this job description and tell me what skills I should highlight in my CV for this role."</p>
    </section>

    <section class="content-section">
      <h2>2. Preparing for a job interview</h2>
      <p>Gemini can quiz you before an interview so you don't go in cold.</p>
      <div class="callout callout--action">
        <p><strong>Try this prompt:</strong></p>
        <p>"I have an interview for a retail assistant job at Next. Ask me five common interview questions one at a time, then give me feedback on my answers."</p>
        <button class="btn btn--copy" data-copy="I have an interview for a retail assistant job at Next. Ask me five common interview questions one at a time, then give me feedback on my answers.">Copy prompt</button>
      </div>
      <p>This is basically free interview coaching, available any time.</p>
    </section>

    <section class="content-section">
      <h2>3. Researching something you don't understand</h2>
      <p>Whether it's for a course or just something you're curious about — Gemini explains things clearly.</p>
      <div class="callout callout--action">
        <p><strong>Try this prompt:</strong></p>
        <p>"Explain how VAT works in the UK, like I'm hearing about it for the first time."</p>
        <button class="btn btn--copy" data-copy="Explain how VAT works in the UK, like I'm hearing about it for the first time.">Copy prompt</button>
      </div>
      <p>If the explanation is too complicated, just reply: <em>"Explain that more simply."</em> It'll try again.</p>
    </section>

    <section class="content-section">
      <h2>4. Planning something</h2>
      <p>Events, trips, budgets — Gemini takes a jumble of information and turns it into a plan.</p>
      <div class="callout callout--action">
        <p><strong>Try this prompt:</strong></p>
        <p>"I want to go to Manchester for a weekend with two friends. We have about £150 each. Help me plan it — travel, where to stay, what to do."</p>
        <button class="btn btn--copy" data-copy="I want to go to Manchester for a weekend with two friends. We have about £150 each. Help me plan it — travel, where to stay, what to do.">Copy prompt</button>
      </div>
    </section>

    <section class="content-section">
      <h2>5. Getting unstuck creatively</h2>
      <p>Stuck on an idea? Gemini's good at generating options quickly.</p>
      <div class="callout callout--action">
        <p><strong>Try this prompt:</strong></p>
        <p>"I want to start a small side hustle selling things. I'm good with my hands and enjoy working outdoors. Give me five realistic ideas."</p>
        <button class="btn btn--copy" data-copy="I want to start a small side hustle selling things. I'm good with my hands and enjoy working outdoors. Give me five realistic ideas.">Copy prompt</button>
      </div>
    </section>

    <section class="activity-section" id="module-3-activity">
      <h2>🎯 Your turn</h2>
      <p>Pick one real task from your life right now — something you actually need to do. Open Gemini. Write a prompt. If the first answer isn't quite right, tell Gemini what to change. Keep going until you get something genuinely useful.</p>
      <div class="callout">
        <p><strong>This is the skill:</strong> not just asking once, but refining until it works.</p>
      </div>
    </section>

  </main>

  <footer class="module-footer">
    <div class="container">
      <div class="module-complete">
        <button class="btn btn--success btn--full" id="complete-module" data-module="3">
          Mark as complete ✓
        </button>
      </div>
      <div class="next-module">
        <p class="next-label">Next up</p>
        <h3>Module 4: Being smart with AI</h3>
        <a href="module-4.html" class="btn btn--primary">Continue →</a>
      </div>
    </div>
  </footer>

  <script src="script.js"></script>

</body>
</html>
```

- [ ] **Step 4: Write `module-4.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Module 4: Being smart with AI | AI Unlocked</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body data-module="4">

  <nav class="module-nav">
    <div class="container">
      <a href="index.html" class="nav-back">← All modules</a>
      <div class="progress-bar" role="progressbar" aria-valuenow="100" aria-valuemin="0" aria-valuemax="100">
        <div class="progress-fill" style="width: 100%"></div>
      </div>
      <span class="progress-label">4 of 4</span>
    </div>
  </nav>

  <header class="module-header module-header--4">
    <div class="container">
      <span class="module-badge">Module 04</span>
      <span class="time-badge">~15 mins</span>
      <h1>Being smart with AI</h1>
      <p class="module-intro">When Gemini gets it wrong, what not to share, and why you're always the one in charge.</p>
    </div>
  </header>

  <main class="module-content container">

    <section class="content-section">
      <h2>Gemini isn't always right</h2>
      <p>Here's the most important thing you'll learn in this course: <strong>Gemini makes things up.</strong></p>
      <p>Not all the time. Not on purpose. But it does.</p>
      <div class="callout callout--warning">
        <p>This is called a <strong>"hallucination."</strong> AI systems sometimes generate text that sounds completely confident — but is factually wrong. Dates, names, statistics, legal facts, medical advice — all of these can come out wrong.</p>
      </div>
      <p>This isn't a reason to not use AI. It's a reason to use it smartly.</p>
    </section>

    <section class="content-section">
      <h2>How to fact-check what Gemini tells you</h2>
      <div class="rules-list">
        <div class="rule"><span class="rule-num">1</span><p><strong>Don't trust it for important facts without checking.</strong> If Gemini tells you something about a law, a health issue, or a statistic — search for it separately on a reliable website.</p></div>
        <div class="rule"><span class="rule-num">2</span><p><strong>Ask it for sources.</strong> Type: "Where did you get that information? Can you give me a source?" Sometimes it admits it's not certain. That's useful.</p></div>
        <div class="rule"><span class="rule-num">3</span><p><strong>If it matters, verify it.</strong> Drafting an Instagram caption? Probably fine. Understanding your employment rights? Check gov.uk too.</p></div>
      </div>
    </section>

    <section class="content-section">
      <h2>What NOT to share with Gemini</h2>
      <p>Gemini processes everything you type. Don't type:</p>
      <ul class="danger-list">
        <li>🔒 <strong>Passwords</strong> — ever, for any reason</li>
        <li>💳 <strong>Bank details</strong> — card numbers, sort codes, account numbers</li>
        <li>🏥 <strong>Your NHS number or medical records</strong></li>
        <li>👤 <strong>Other people's personal information</strong> without their permission</li>
        <li>💼 <strong>Sensitive work information</strong> — private company data</li>
      </ul>
      <div class="callout">
        <p><strong>General rule:</strong> If you wouldn't post it publicly on social media, don't type it into Gemini.</p>
      </div>
    </section>

    <section class="content-section">
      <h2>AI can have biases</h2>
      <p>Gemini was trained on text from the internet. The internet reflects the real world — and the real world isn't always fair.</p>
      <p>If Gemini says something that feels wrong or unfair, you can push back: <em>"That doesn't seem right — can you look at that differently?"</em></p>
      <p>You're not stuck with its first answer.</p>
    </section>

    <section class="content-section">
      <h2>You're always in charge</h2>
      <div class="callout">
        <p>A sat nav suggests a route. You decide whether to take it. If it tries to send you down a road that doesn't exist, you don't drive off a cliff — you use your judgment.</p>
        <p>Same with Gemini. It gives you options, drafts, and ideas. <strong>You decide what to use, what to change, and what to ignore.</strong></p>
      </div>
    </section>

    <section class="activity-section" id="module-4-activity">
      <h2>🎯 Catch the mistake</h2>
      <p>Gemini wrote this paragraph. One thing in it is wrong. Can you spot it?</p>
      <div class="fact-check-box">
        <p>"The Eiffel Tower is located in Paris, France. It was built in 1901 by engineer Gustave Eiffel and stands approximately 250 metres tall. It is one of the most visited monuments in the world, attracting around 7 million visitors per year."</p>
      </div>
      <div class="fact-check-reveal" id="fact-check-reveal" hidden>
        <p>✅ <strong>Answer:</strong> Two things were wrong! The Eiffel Tower was completed in <strong>1889</strong>, not 1901 — and it stands <strong>330 metres</strong> tall, not 250 metres.</p>
      </div>
      <button class="btn btn--primary" id="reveal-answer">Show the answer</button>
    </section>

    <section class="completion-section" id="completion-section" hidden>
      <div class="completion-card">
        <p class="completion-emoji">🎉</p>
        <h2>You've finished AI Unlocked!</h2>
        <p>You know what AI is, how to talk to Gemini, how to use it for real tasks, and how to use it safely.</p>
        <p>That puts you ahead of most people.</p>
        <a href="index.html" class="btn btn--primary">Back to all modules</a>
      </div>
    </section>

  </main>

  <footer class="module-footer">
    <div class="container">
      <div class="module-complete">
        <button class="btn btn--success btn--full" id="complete-module" data-module="4">
          Finish the course ✓
        </button>
      </div>
    </div>
  </footer>

  <script src="script.js"></script>

</body>
</html>
```

- [ ] **Step 5: Open each module page in a browser and verify structure looks correct (no JS yet)**

Expected: Headers, content sections, activity sections, and footers render. Navigation back link works. No layout breakages (may be unstyled at this point).

- [ ] **Step 6: Commit**

```bash
git add module-1.html module-2.html module-3.html module-4.html
git commit -m "feat: add all four module HTML pages"
```

---

## Task 5: CSS — styles.css

**Files:**
- Create: `styles.css`

- [ ] **Step 1: Write `styles.css`**

```css
/* =============================================
   AI Unlocked — styles.css
   Mobile-first. CSS custom properties.
   ============================================= */

/* --- Custom Properties --- */
:root {
  --color-orange:   #F97316;
  --color-green:    #22C55E;
  --color-m1:       #3B82F6;
  --color-m2:       #F97316;
  --color-m3:       #22C55E;
  --color-m4:       #A855F7;
  --color-text:     #1E1B4B;
  --color-muted:    #6B7280;
  --color-bg:       #F8FAFC;
  --color-white:    #FFFFFF;
  --color-warning:  #FEF3C7;
  --color-border:   #E5E7EB;
  --color-danger:   #FEE2E2;
  --radius:         12px;
  --radius-sm:      8px;
  --shadow:         0 2px 12px rgba(0,0,0,0.08);
  --shadow-hover:   0 4px 20px rgba(0,0,0,0.14);
  --font:           -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --max-width:      720px;
  --spacing:        1.5rem;
}

/* --- Reset & Base --- */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
  font-family: var(--font);
  font-size: 1.1rem;
  line-height: 1.7;
  color: var(--color-text);
  background: var(--color-bg);
}

h1 { font-size: 2rem; font-weight: 800; line-height: 1.2; }
h2 { font-size: 1.5rem; font-weight: 700; line-height: 1.3; margin-bottom: 0.75rem; }
h3 { font-size: 1.25rem; font-weight: 700; line-height: 1.3; }

p { margin-bottom: 1rem; }
p:last-child { margin-bottom: 0; }

a { color: var(--color-orange); text-decoration: underline; }
a:hover { opacity: 0.8; }

ul, ol { padding-left: 1.5rem; margin-bottom: 1rem; }
li { margin-bottom: 0.4rem; }

strong { font-weight: 700; }
em { font-style: italic; }

/* --- Layout --- */
.container {
  width: 100%;
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 1.25rem;
}

/* --- Buttons --- */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.75rem 1.5rem;
  border-radius: var(--radius-sm);
  font-size: 1rem;
  font-weight: 700;
  font-family: var(--font);
  cursor: pointer;
  border: none;
  text-decoration: none;
  transition: transform 0.1s, box-shadow 0.1s;
  min-height: 48px;
}
.btn:hover { transform: translateY(-1px); box-shadow: var(--shadow-hover); }
.btn:active { transform: translateY(0); }

.btn--primary  { background: var(--color-orange); color: var(--color-white); }
.btn--success  { background: var(--color-green);  color: var(--color-white); }
.btn--copy     { background: var(--color-white); color: var(--color-text); border: 2px solid var(--color-border); padding: 0.5rem 1rem; font-size: 0.9rem; }
.btn--full     { width: 100%; }

/* --- Site Header --- */
.site-header {
  background: var(--color-white);
  border-bottom: 3px solid var(--color-orange);
  padding: 2rem 0;
  text-align: center;
}
.logo {
  font-size: 2rem;
  font-weight: 900;
  color: var(--color-orange);
  letter-spacing: -0.5px;
  margin-bottom: 0.5rem;
}
.tagline {
  color: var(--color-muted);
  font-size: 1rem;
  margin-bottom: 0.25rem;
}
.partner { font-size: 0.9rem; color: var(--color-muted); }

/* --- Home Intro --- */
.intro {
  text-align: center;
  padding: 2.5rem 0 1.5rem;
}
.intro h2 { margin-bottom: 0.75rem; }
.intro p { color: var(--color-muted); max-width: 540px; margin: 0 auto; }

/* --- Module Cards Grid --- */
.modules-grid {
  display: grid;
  gap: 1.25rem;
  padding: 1.5rem 0 3rem;
}

.module-card {
  background: var(--color-white);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 1.5rem;
  border-top: 5px solid var(--color-border);
  transition: box-shadow 0.2s, transform 0.2s;
}
.module-card:hover { box-shadow: var(--shadow-hover); transform: translateY(-2px); }

.module-card--1 { border-top-color: var(--color-m1); }
.module-card--2 { border-top-color: var(--color-m2); }
.module-card--3 { border-top-color: var(--color-m3); }
.module-card--4 { border-top-color: var(--color-m4); }

.module-card__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}
.module-number {
  font-size: 2rem;
  font-weight: 900;
  color: var(--color-border);
  line-height: 1;
}
.module-card--1 .module-number { color: var(--color-m1); }
.module-card--2 .module-number { color: var(--color-m2); }
.module-card--3 .module-number { color: var(--color-m3); }
.module-card--4 .module-number { color: var(--color-m4); }

.module-time {
  font-size: 0.85rem;
  color: var(--color-muted);
  background: var(--color-bg);
  padding: 0.2rem 0.6rem;
  border-radius: 20px;
}
.module-card__title { margin-bottom: 0.5rem; }
.module-card__desc  { color: var(--color-muted); font-size: 0.95rem; margin-bottom: 1.25rem; }

.module-card__footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}
.module-status {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-muted);
}
.module-status--complete { color: var(--color-green); }

/* --- Module Navigation Bar --- */
.module-nav {
  background: var(--color-white);
  border-bottom: 1px solid var(--color-border);
  padding: 0.75rem 0;
  position: sticky;
  top: 0;
  z-index: 100;
}
.module-nav .container {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.nav-back {
  font-size: 0.9rem;
  font-weight: 600;
  white-space: nowrap;
  text-decoration: none;
  color: var(--color-text);
}
.nav-back:hover { color: var(--color-orange); }

.progress-bar {
  flex: 1;
  height: 8px;
  background: var(--color-border);
  border-radius: 4px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: var(--color-orange);
  border-radius: 4px;
  transition: width 0.3s ease;
}
.progress-label {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-muted);
  white-space: nowrap;
}

/* --- Module Header --- */
.module-header {
  background: var(--color-m1);
  color: var(--color-white);
  padding: 2.5rem 0 2rem;
}
.module-header--1 { background: var(--color-m1); }
.module-header--2 { background: var(--color-m2); }
.module-header--3 { background: var(--color-m3); }
.module-header--4 { background: var(--color-m4); }

.module-badge {
  display: inline-block;
  background: rgba(255,255,255,0.25);
  color: var(--color-white);
  font-size: 0.8rem;
  font-weight: 700;
  padding: 0.2rem 0.6rem;
  border-radius: 20px;
  margin-right: 0.5rem;
  margin-bottom: 1rem;
}
.time-badge {
  display: inline-block;
  background: rgba(255,255,255,0.15);
  color: rgba(255,255,255,0.9);
  font-size: 0.8rem;
  padding: 0.2rem 0.6rem;
  border-radius: 20px;
  margin-bottom: 1rem;
}
.module-header h1 { color: var(--color-white); margin-bottom: 0.75rem; }
.module-intro { color: rgba(255,255,255,0.9); font-size: 1.1rem; }

/* --- Module Content --- */
.module-content { padding: 2rem 0; }

.content-section {
  background: var(--color-white);
  border-radius: var(--radius);
  padding: 1.75rem;
  margin-bottom: 1.25rem;
  box-shadow: var(--shadow);
}

/* --- Callouts --- */
.callout {
  background: var(--color-bg);
  border-left: 4px solid var(--color-orange);
  border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
  padding: 1rem 1.25rem;
  margin: 1rem 0;
}
.callout--action { border-left-color: var(--color-green); background: #F0FDF4; }
.callout--warning { border-left-color: #F59E0B; background: var(--color-warning); }

/* --- Steps List --- */
.steps-list { display: flex; flex-direction: column; gap: 0.75rem; margin: 1rem 0; }
.step {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}
.step-num {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  min-width: 32px;
  background: var(--color-orange);
  color: var(--color-white);
  border-radius: 50%;
  font-weight: 700;
  font-size: 0.9rem;
}

/* --- Rules List (Module 4) --- */
.rules-list { display: flex; flex-direction: column; gap: 0.75rem; margin: 1rem 0; }
.rule { display: flex; gap: 1rem; align-items: flex-start; }
.rule-num {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  min-width: 32px;
  background: var(--color-m4);
  color: var(--color-white);
  border-radius: 50%;
  font-weight: 700;
  font-size: 0.9rem;
}

/* --- Comparison Cards (Module 2) --- */
.comparison-cards {
  display: grid;
  gap: 1rem;
  margin: 1rem 0;
}
.comparison-card {
  border-radius: var(--radius-sm);
  padding: 1rem;
}
.comparison-card--bad  { background: var(--color-danger);  border-left: 4px solid #EF4444; }
.comparison-card--good { background: #F0FDF4; border-left: 4px solid var(--color-green); }
.comparison-label  { font-weight: 700; margin-bottom: 0.4rem; font-size: 0.9rem; }
.comparison-prompt { font-style: italic; margin-bottom: 0.4rem; }
.comparison-result { font-size: 0.9rem; color: var(--color-muted); margin: 0; }

/* --- Comparison Table (Module 2) --- */
.comparison-table { margin: 1rem 0; }
.comparison-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}
.col-bad  { background: var(--color-danger);  border-radius: var(--radius-sm); padding: 0.6rem 0.75rem; font-size: 0.9rem; }
.col-good { background: #F0FDF4; border-radius: var(--radius-sm); padding: 0.6rem 0.75rem; font-size: 0.9rem; }
.label { font-weight: 700; margin-right: 0.25rem; }

/* --- Prompt Cards (Module 2 & 3) --- */
.prompt-cards { display: flex; flex-direction: column; gap: 1rem; margin: 1.25rem 0; }
.prompt-card {
  background: var(--color-bg);
  border: 2px solid var(--color-border);
  border-radius: var(--radius);
  padding: 1.25rem;
}
.prompt-card__label {
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--color-orange);
  margin-bottom: 0.5rem;
}
.prompt-card__text {
  font-style: italic;
  margin-bottom: 0.75rem;
}

/* --- Danger List (Module 4) --- */
.danger-list { list-style: none; padding: 0; margin: 1rem 0; }
.danger-list li {
  padding: 0.5rem;
  background: var(--color-danger);
  border-radius: var(--radius-sm);
  margin-bottom: 0.4rem;
}

/* --- Fact Check Box (Module 4) --- */
.fact-check-box {
  background: var(--color-bg);
  border: 2px dashed var(--color-border);
  border-radius: var(--radius);
  padding: 1.25rem;
  font-style: italic;
  margin-bottom: 1rem;
}
.fact-check-reveal {
  background: #F0FDF4;
  border-left: 4px solid var(--color-green);
  border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
  padding: 1rem 1.25rem;
  margin-bottom: 1rem;
}

/* --- Activity Section --- */
.activity-section {
  background: #FFF7ED;
  border: 2px solid #FED7AA;
  border-radius: var(--radius);
  padding: 1.75rem;
  margin-bottom: 1.25rem;
}
.activity-section h2 { color: var(--color-orange); }

/* --- Quiz --- */
.quiz { margin-top: 1.25rem; }
.quiz-question {
  background: var(--color-white);
  border-radius: var(--radius-sm);
  padding: 1rem;
  margin-bottom: 0.75rem;
  border: 2px solid var(--color-border);
}
.quiz-question p { font-weight: 600; margin-bottom: 0.75rem; }
.quiz-options { display: flex; flex-direction: column; gap: 0.5rem; }
.quiz-option {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.5rem 0.75rem;
  border-radius: var(--radius-sm);
  cursor: pointer;
  border: 2px solid var(--color-border);
  background: var(--color-white);
  font-family: var(--font);
  font-size: 1rem;
  text-align: left;
  transition: border-color 0.15s, background 0.15s;
  min-height: 48px;
}
.quiz-option:hover { border-color: var(--color-orange); background: #FFF7ED; }
.quiz-option.selected { border-color: var(--color-orange); background: #FFF7ED; }
.quiz-option.correct  { border-color: var(--color-green); background: #F0FDF4; }
.quiz-option.incorrect { border-color: #EF4444; background: var(--color-danger); }

#quiz-module1-submit { margin-top: 1rem; }
.quiz-result {
  margin-top: 1rem;
  padding: 1rem;
  border-radius: var(--radius-sm);
  font-weight: 600;
}
.quiz-result--pass { background: #F0FDF4; color: #166534; border: 2px solid var(--color-green); }
.quiz-result--retry { background: var(--color-warning); color: #92400E; border: 2px solid #F59E0B; }

/* --- Module Footer --- */
.module-footer {
  background: var(--color-white);
  border-top: 1px solid var(--color-border);
  padding: 2rem 0 3rem;
}
.module-complete { margin-bottom: 1.5rem; }
.next-module { text-align: center; }
.next-label { font-size: 0.85rem; text-transform: uppercase; letter-spacing: 0.05em; color: var(--color-muted); margin-bottom: 0.25rem; }
.next-module h3 { margin-bottom: 1rem; }

/* --- Completion Section --- */
.completion-section { padding: 2rem 0; }
.completion-card {
  background: var(--color-white);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 2.5rem;
  text-align: center;
}
.completion-emoji { font-size: 3rem; margin-bottom: 1rem; }
.completion-card h2 { margin-bottom: 0.75rem; }
.completion-card p { color: var(--color-muted); margin-bottom: 0.75rem; }
.completion-card .btn { margin-top: 1rem; }

/* --- Site Footer --- */
.site-footer {
  background: var(--color-text);
  color: rgba(255,255,255,0.7);
  padding: 1.5rem 0;
  text-align: center;
  font-size: 0.9rem;
}
.site-footer a { color: var(--color-orange); }

/* --- Examples / Cant Lists --- */
.examples-list { list-style: none; padding: 0; }
.examples-list li { padding: 0.4rem 0; border-bottom: 1px solid var(--color-border); }
.examples-list li:last-child { border-bottom: none; }
.cant-list li { margin-bottom: 0.6rem; }

/* =============================================
   Responsive — Tablet and up
   ============================================= */
@media (min-width: 600px) {
  h1 { font-size: 2.5rem; }
  .modules-grid { grid-template-columns: 1fr 1fr; }
  .comparison-cards { grid-template-columns: 1fr 1fr; }
  .prompt-cards { flex-direction: row; }
  .prompt-card { flex: 1; }
}
```

- [ ] **Step 2: Open `index.html` in a browser. Verify:**
  - Module cards display in a grid (2 columns on tablet, 1 on mobile)
  - Correct accent colour on each card top border
  - Buttons are large and tappable
  - Open `module-1.html` — header background is blue, progress bar shows 25%

- [ ] **Step 3: Commit**

```bash
git add styles.css
git commit -m "feat: add complete CSS — layout, components, module themes"
```

---

## Task 6: JavaScript — script.js

**Files:**
- Create: `script.js`

- [ ] **Step 1: Write `script.js`**

```javascript
/* =============================================
   AI Unlocked — script.js
   Progress tracking, quiz, copy buttons, reveal
   ============================================= */

'use strict';

// ---- Progress Tracking ----

const STORAGE_KEY = 'ai-unlocked-progress';

/**
 * Load progress from localStorage.
 * @returns {{ completed: number[] }}
 */
function loadProgress() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? JSON.parse(raw) : { completed: [] };
  } catch {
    return { completed: [] };
  }
}

/**
 * Save progress to localStorage.
 * @param {{ completed: number[] }} progress
 */
function saveProgress(progress) {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(progress));
  } catch {
    // localStorage unavailable — silently continue
  }
}

/**
 * Mark a module as complete.
 * @param {number} moduleNum
 */
function markComplete(moduleNum) {
  const progress = loadProgress();
  if (!progress.completed.includes(moduleNum)) {
    progress.completed.push(moduleNum);
    saveProgress(progress);
  }
}

/**
 * Check if a module is complete.
 * @param {number} moduleNum
 * @returns {boolean}
 */
function isComplete(moduleNum) {
  return loadProgress().completed.includes(moduleNum);
}

// ---- Home Page: Update module card statuses ----

function updateHomePageStatuses() {
  const statusEls = document.querySelectorAll('[data-status-module]');
  statusEls.forEach(el => {
    const moduleNum = parseInt(el.dataset.statusModule, 10);
    if (isComplete(moduleNum)) {
      el.textContent = '✓ Complete';
      el.classList.add('module-status--complete');
    }
  });
}

// ---- Module Page: "Mark as complete" button ----

function initCompleteButton() {
  const btn = document.getElementById('complete-module');
  if (!btn) return;

  const moduleNum = parseInt(btn.dataset.module, 10);

  if (isComplete(moduleNum)) {
    btn.textContent = '✓ Completed';
    btn.disabled = true;
    // Show completion section on module 4
    showCompletionIfFinal(moduleNum);
  }

  btn.addEventListener('click', () => {
    markComplete(moduleNum);
    btn.textContent = '✓ Completed';
    btn.disabled = true;
    showCompletionIfFinal(moduleNum);
  });
}

function showCompletionIfFinal(moduleNum) {
  if (moduleNum === 4) {
    const section = document.getElementById('completion-section');
    if (section) section.hidden = false;
  }
}

// ---- Module 1 Quiz ----

const QUIZ_DATA = [
  {
    question: 'Spotify recommending songs based on what you\'ve been listening to',
    options: ['Uses AI', 'Does not use AI'],
    correct: 0
  },
  {
    question: 'A calculator working out 15% of £85',
    options: ['Uses AI', 'Does not use AI'],
    correct: 1
  },
  {
    question: 'TikTok deciding which videos appear on your For You page',
    options: ['Uses AI', 'Does not use AI'],
    correct: 0
  },
  {
    question: 'Your phone\'s autocorrect changing a word as you type',
    options: ['Uses AI', 'Does not use AI'],
    correct: 0
  },
  {
    question: 'A light switch turning on when you press it',
    options: ['Uses AI', 'Does not use AI'],
    correct: 1
  }
];

/**
 * Render the quiz into #quiz-module1.
 */
function initQuiz() {
  const container = document.getElementById('quiz-module1');
  if (!container) return;

  const submitBtn = document.getElementById('quiz-module1-submit');
  const resultEl  = document.getElementById('quiz-module1-result');

  // Track selected answers: index = question index, value = selected option index or null
  const selected = new Array(QUIZ_DATA.length).fill(null);

  QUIZ_DATA.forEach((q, qi) => {
    const questionEl = document.createElement('div');
    questionEl.className = 'quiz-question';
    questionEl.innerHTML = `<p>${qi + 1}. ${q.question}</p>`;

    const optionsEl = document.createElement('div');
    optionsEl.className = 'quiz-options';

    q.options.forEach((opt, oi) => {
      const btn = document.createElement('button');
      btn.className = 'quiz-option';
      btn.textContent = opt;
      btn.setAttribute('type', 'button');
      btn.setAttribute('aria-label', `Question ${qi + 1}: ${opt}`);

      btn.addEventListener('click', () => {
        // Deselect all options in this question
        optionsEl.querySelectorAll('.quiz-option').forEach(b => b.classList.remove('selected'));
        btn.classList.add('selected');
        selected[qi] = oi;

        // Enable submit when all questions answered
        if (selected.every(v => v !== null)) {
          submitBtn.disabled = false;
        }
      });

      optionsEl.appendChild(btn);
    });

    questionEl.appendChild(optionsEl);
    container.appendChild(questionEl);
  });

  submitBtn.addEventListener('click', () => {
    let correct = 0;

    QUIZ_DATA.forEach((q, qi) => {
      const questionEl = container.querySelectorAll('.quiz-question')[qi];
      const options = questionEl.querySelectorAll('.quiz-option');

      options.forEach((btn, oi) => {
        btn.disabled = true;
        if (oi === q.correct) btn.classList.add('correct');
        if (oi === selected[qi] && selected[qi] !== q.correct) btn.classList.add('incorrect');
      });

      if (selected[qi] === q.correct) correct++;
    });

    submitBtn.disabled = true;
    resultEl.hidden = false;

    if (correct === QUIZ_DATA.length) {
      resultEl.className = 'quiz-result quiz-result--pass';
      resultEl.textContent = `🎉 ${correct}/${QUIZ_DATA.length} — you got them all! AI is everywhere.`;
    } else {
      resultEl.className = 'quiz-result quiz-result--retry';
      resultEl.textContent = `${correct}/${QUIZ_DATA.length} correct — check the highlighted answers above.`;
    }
  });
}

// ---- Copy Prompt Buttons ----

function initCopyButtons() {
  const buttons = document.querySelectorAll('[data-copy]');
  buttons.forEach(btn => {
    btn.addEventListener('click', async () => {
      const text = btn.dataset.copy;
      try {
        await navigator.clipboard.writeText(text);
        const original = btn.textContent;
        btn.textContent = 'Copied!';
        setTimeout(() => { btn.textContent = original; }, 2000);
      } catch {
        // Clipboard API unavailable — fall back to showing the text is ready
        btn.textContent = 'Ready to copy';
        setTimeout(() => { btn.textContent = 'Copy prompt'; }, 2000);
      }
    });
  });
}

// ---- Module 4: Reveal answer button ----

function initRevealAnswer() {
  const btn = document.getElementById('reveal-answer');
  if (!btn) return;
  btn.addEventListener('click', () => {
    const reveal = document.getElementById('fact-check-reveal');
    if (reveal) {
      reveal.hidden = false;
      btn.textContent = 'Answer shown above ↑';
      btn.disabled = true;
    }
  });
}

// ---- Init ----

document.addEventListener('DOMContentLoaded', () => {
  updateHomePageStatuses();  // runs on home page — no-ops on module pages
  initCompleteButton();      // runs on module pages — no-ops on home page
  initQuiz();                // runs on module-1 only — no-ops elsewhere
  initCopyButtons();         // runs on any page with copy buttons
  initRevealAnswer();        // runs on module-4 only — no-ops elsewhere
});
```

- [ ] **Step 2: Test progress tracking in browser console**

Open `index.html` in browser. Open console (F12). Run:

```javascript
// Test: module starts as not complete
console.assert(!isComplete(1), 'Module 1 should not be complete');

// Test: marking complete saves correctly
markComplete(1);
console.assert(isComplete(1), 'Module 1 should be complete after marking');

// Test: loadProgress returns correct structure
const p = loadProgress();
console.assert(Array.isArray(p.completed), 'progress.completed should be an array');
console.assert(p.completed.includes(1), 'completed should include module 1');

// Reset for manual testing
localStorage.removeItem('ai-unlocked-progress');
console.log('Reset complete. Reload the page to test fresh state.');
```

Expected: All three `console.assert` calls pass silently. No assertion errors in console.

- [ ] **Step 3: Test quiz manually**

Open `module-1.html`. Verify:
- 5 quiz questions render
- Submit button is disabled until all 5 answered
- Selecting an option highlights it
- Submitting shows correct/incorrect highlighting and a score message

- [ ] **Step 4: Test copy buttons manually**

Open `module-2.html`. Click "Copy prompt" on each card. Expected: button text changes to "Copied!" for 2 seconds, then resets.

- [ ] **Step 5: Test complete button**

Open `module-1.html`. Click "Mark as complete". Expected:
- Button text changes to "✓ Completed" and becomes disabled
- Return to `index.html` — Module 1 card shows "✓ Complete" in green
- Reload `module-1.html` — button is still disabled (state persisted in localStorage)

- [ ] **Step 6: Test Module 4 completion flow**

Open `module-4.html`. Click "Finish the course". Expected: completion section appears ("You've finished AI Unlocked! 🎉").

- [ ] **Step 7: Commit**

```bash
git add script.js
git commit -m "feat: add progress tracking, quiz, copy buttons, and reveal answer"
```

---

## Task 7: Final QA Pass + GitHub Issues

**Files:**
- Create: `stages/05_review/output/review-notes.md`

- [ ] **Step 1: Link check**

Open each page and click every internal link. Verify:
- `index.html` → All 4 module card links open correct pages
- Each module page → "← All modules" returns to `index.html`
- Each module page → "Continue →" button opens the next module
- `module-4.html` → No "Continue →" link (last module)
- `module-4.html` completion card → "Back to all modules" returns to `index.html`

- [ ] **Step 2: Mobile check**

Open Chrome DevTools (F12) → Toggle device toolbar → Set to iPhone SE (375px width). Check every page. Verify:
- No horizontal scroll
- All buttons have adequate tap target size (min 48px height)
- Text is readable without zooming
- Progress bar is visible
- Quiz options are tappable

- [ ] **Step 3: Plain English audit**

Search each HTML file for banned phrases from `_config/voice.md`:

```bash
grep -rni "leverage\|utilise\|in conclusion\|it is important to note\|artificial intelligence" *.html
```

Expected: no matches.

- [ ] **Step 4: Progress persistence check**

1. Open `index.html`. Complete Module 1. Check "✓ Complete" appears on card.
2. Close the browser tab completely.
3. Re-open `index.html`. Verify Module 1 still shows "✓ Complete".

- [ ] **Step 5: Write `stages/05_review/output/review-notes.md`**

```markdown
# Review Notes — AI Unlocked

Date: 2026-05-25

## Links
- [ ] index.html → module-1.html ✓
- [ ] index.html → module-2.html ✓
- [ ] index.html → module-3.html ✓
- [ ] index.html → module-4.html ✓
- [ ] All module nav-back links → index.html ✓
- [ ] module-1 Continue → module-2 ✓
- [ ] module-2 Continue → module-3 ✓
- [ ] module-3 Continue → module-4 ✓
- [ ] module-4 completion card → index.html ✓

## Mobile (375px)
- [ ] No horizontal overflow ✓
- [ ] Buttons ≥ 48px tap target ✓
- [ ] Text readable without zoom ✓

## Progress
- [ ] markComplete saves to localStorage ✓
- [ ] Persists after browser close ✓
- [ ] Home page statuses update on load ✓

## Plain English
- [ ] No banned phrases in any HTML file ✓

## Notes
Update this file with any issues found and their resolutions.
```

- [ ] **Step 6: Commit final state**

```bash
git add stages/05_review/output/review-notes.md
git commit -m "chore: add QA review notes"
```

- [ ] **Step 7: Create GitHub Issues from this plan**

Run these `gh` commands to create one issue per task:

```bash
gh issue create --title "Task 1: ICM workspace setup" --body "Set up CLAUDE.md, CONTEXT.md, _config/ files, stage CONTEXT.md files, and setup/questionnaire.md. See implementation plan for full details." --label "setup"

gh issue create --title "Task 2: Module content files" --body "Write all four module content markdown files in stages/01_content/output/. See implementation plan for complete content." --label "content"

gh issue create --title "Task 3: Home page (index.html)" --body "Build the home page with 4 module cards, progress indicators, site header, and footer." --label "frontend"

gh issue create --title "Task 4: Module HTML pages" --body "Build module-1.html through module-4.html using the standard module template with correct headers, content sections, activity areas, and footers." --label "frontend"

gh issue create --title "Task 5: CSS (styles.css)" --body "Write complete mobile-first stylesheet covering reset, typography, layout, cards, module themes, quiz, callouts, buttons, and responsive breakpoints." --label "frontend"

gh issue create --title "Task 6: JavaScript (script.js)" --body "Implement progress tracking (localStorage), Module 1 quiz, copy-to-clipboard buttons, Module 4 reveal answer, and Module 4 completion state." --label "frontend"

gh issue create --title "Task 7: Final QA pass" --body "Link check all pages, mobile check at 375px, plain English audit, progress persistence check, and write review-notes.md." --label "qa"
```

- [ ] **Step 8: Final push to GitHub**

```bash
git push origin main
```

---

## Self-Review

**Spec coverage check:**
- ✅ 4 modules with goals, content, activities — Tasks 2, 3, 4
- ✅ Website format, mobile-first — Task 5
- ✅ No login, localStorage progress — Task 6
- ✅ Google Gemini featured throughout — Tasks 2, 4
- ✅ Friendly tone, plain English — Tasks 1 (_config/voice.md), 7 (audit)
- ✅ Sporting Chance branding — Tasks 1 (_config/brand.md), 5
- ✅ ICM workspace structure — Task 1
- ✅ GitHub issues — Task 7

**Placeholder scan:** No TBDs, TODOs, or incomplete steps found.

**Type consistency:** All JS function names (`loadProgress`, `saveProgress`, `markComplete`, `isComplete`) used consistently across Task 6. All HTML IDs (`quiz-module1`, `quiz-module1-submit`, `quiz-module1-result`, `complete-module`, `reveal-answer`, `fact-check-reveal`, `completion-section`) match between Task 4 HTML and Task 6 JS.
