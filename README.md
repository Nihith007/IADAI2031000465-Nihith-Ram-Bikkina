# IADAI2031000465-Nihith Ram Bikkina

# Candidate Name - Nihith Ram Bikkina

# Candidate Registration Number - 1000465

# CRS Name: Artificial Intelligence

# Course Name - Critical and Creative Thinking

# School name - Birla Open Minds International School, Kollur

# Summative Assessment

# MindPatch: AI-Assisted Digital Detox and Wellness Planner

# 🌿 MindPatch — AI-Assisted Digital Detox & Wellness Planner

> 🔧 **Before you submit:** paste your two Figma links below, set both to **"Anyone with the link can view"**, then search this file for `[` to make sure no placeholder is left.

### 🔗 Project links
| Resource | Link |
|---|---|
| ▶️ **Figma prototype (hi-fi, clickable)** | https://pony-east-43174066.figma.site/ |
| 🖼️ **Figma wireframes (low-fi)** | https://www.figma.com/proto/1dY0DqUC4M2rpxucDf8nOs/MindPatch-%E2%80%93-Wireframes--Low-Fi-?node-id=2-155&t=IYhNIPuXR3ckznzT-0&scaling=min-zoom&content-scaling=fixed&page-id=1%3A4 |

**Files in this repository:** AI logic flowchart [`ai_flowchart.png`](ai_flowchart.png) · simulated behaviour log [`Simulated_behaviour_log.csv`](Simulated_behaviour_log.csv) · screenshots in [`screenshots/`](screenshots) · research visuals in [`research/`](research) · before/after iteration images in [`iterations/`](iterations).

---

## Table of contents
1. [Project overview](#1-project-overview)
2. [Problem statement & users](#2-problem-statement--users)
3. [Research findings](#3-research-findings)
4. [Competitor / app analysis](#4-competitor--app-analysis)
5. [Personas & empathy map](#5-personas--empathy-map)
6. [Behaviour-change design](#6-behaviour-change-design)
7. [Ideation (SCAMPER)](#7-ideation-scamper)
8. [Features](#8-features)
9. [App flow & navigation](#9-app-flow--navigation)
10. [Wireframes & prototype](#10-wireframes--prototype)
11. [AI logic (simulated)](#11-ai-logic-simulated)
12. [Design system & accessibility](#12-design-system--accessibility)
13. [Ethics, privacy & safety](#13-ethics-privacy--safety)
14. [Testing & iteration](#14-testing--iteration)
15. [Intended impact & limitations](#15-intended-impact--limitations)
16. [Future work](#16-future-work)
17. [Repository structure](#17-repository-structure)
18. [Tools](#18-tools)
19. [References](#19-references)

---

## 1. Project overview
MindPatch is a prototype for students facing **screen fatigue and academic stress**. Instead of blocking apps or shaming screen use, it helps students **notice** how mood and screen time connect and then offers **small, skippable breaks** that fit around their schedule.

**Purpose:** promote mindful technology use, emotional regulation and healthier daily routines.
**Approach:** human-centred design (Empathize → Define → Ideate → Prototype → Test) with a **rule-based, simulated AI** — no model is trained and no real user data is collected.

**The five compulsory features (all prototyped):**
1. Mood Logging  2. Screen-Time Input Dashboard  3. AI-Generated Detox Planner  4. Gratitude Journal  5. Habit Tracker with Rewards — plus a 6th screen, Daily Wellness Tips.

---

## 2. Problem statement & users
**Problem statement:** *Students need a gentle, private way to notice how screen use and mood interact, and to take small breaks that fit their schedule.*

**How Might We…**
- HMW help students notice the link between screen time and mood without feeling judged?
- HMW suggest breaks at moments when a student can actually take them?
- HMW build healthy routines that forgive missed days?
- HMW make an "AI" suggestion feel trustworthy and transparent rather than intrusive?

**Target users:** school and college students (≈16–24) who study and socialise on screens, with deadlines, exams and late-night phone use.

---

## 3. Research findings
Secondary research (peer-reviewed reviews and studies, usability and calm-technology sources) shaped the design:

| # | Finding | Source | Design decision it drove |
|---|---|---|---|
| 1 | Reviews and large studies find **mixed and mostly small** associations between screen time and adolescent mental health. Most evidence is correlational, so cause and effect cannot be separated. | Odgers & Jensen (2020) | **Balance, not bans.** No blame or alarm messaging; focus on self-awareness. |
| 2 | **Screen time alone is a crude measure** — the type and context of use matter. The same review notes most wellness and mental-health apps were not designed for adolescents. | Odgers & Jensen (2020) | The planner combines **screen time + mood + schedule**, not minutes alone; the app is designed specifically for students. |
| 3 | In large national datasets, technology use explained **less than 1% (about 0.4%)** of the variation in adolescent well-being. | Orben & Przybylski (2019) | Avoid over-claiming; thresholds are **soft, user-adjustable defaults**. |
| 4 | Undergraduates who **limited Facebook, Instagram and Snapchat** use (about 10 minutes per platform per day) for three weeks showed **reductions in loneliness and depression**. | Hunt et al. (2018) | Supports **small, time-bound breaks** and a personal daily goal. |
| 5 | Behaviour happens when **motivation, ability and a prompt** come together; making the action tiny raises ability. | Fogg (2009) | **5–30 minute breaks**; prompts timed **after the user's busy periods**. |
| 6 | **Calm technology** should require the smallest amount of attention and inform without overwhelming. | Case (2015) | **Minimalist UI, gentle nudges, easy dismiss/snooze.** |

> ℹ️ **Note on thresholds:** the 120-minute and 240-minute lines are **design defaults chosen for this prototype**, not clinical cut-offs. Users can change their daily goal during onboarding.

---

## 4. Competitor / app analysis
| App | Useful features | Limitation (for this brief) | What MindPatch borrows / does differently |
|---|---|---|---|
| **Headspace** | Guided breathing and meditation; calm tone | Content-led; not connected to the user's own screen-time and schedule | Short **breathing breaks** triggered by the user's mood + screen time |
| **Forest** | Visual reward (growing trees) for staying off the phone; focus timers | Centres on focus, not on mood or emotional context | **Leaf badges** as visual rewards, linked to wellness habits |
| **Reflectly** | Journaling prompts; mood tracking | Mood is not related to screen use or to a suggested action | **Three-good-things** journal + a planner that links mood → action |

*(Update this table with your own hands-on notes and screenshots if you have them.)*

---

## 5. Personas & empathy map
> These are **proto-personas** built from secondary research (not from interviews).

### Persona A — Riya, 18, first-year undergraduate *(primary)*
- **Context:** shares a hostel room; studies on laptop, scrolls on phone between tasks; deadlines cluster at month-end.
- **Goals:** feel less drained, sleep earlier, stay on top of coursework.
- **Pain points:** doom-scrolling when stressed; guilt after wasting time; apps that nag.
- **Needs:** a quick, judgement-free check-in; suggestions that fit around lectures.
- **Quote:** *"I don't want another app that makes me feel bad about my phone."*

### Persona B — Sam, 20, second-year computer-science student
- **Context:** 7+ hours of screen time for study and projects; packed timetable.
- **Goals:** fewer eye-strain headaches, regular breaks, better focus.
- **Pain points:** forgets to take breaks; ignores generic reminders.
- **Needs:** reminders that respect busy blocks; simple data; low friction.

### Persona C — Dev, 17, final-year school student
- **Context:** board-exam pressure; low mood at night; shares a family phone.
- **Goals:** calm evenings, privacy, someone to talk to when overwhelmed.
- **Pain points:** worry about who can see his journal; stress about "falling behind".
- **Needs:** privacy-first design, clear deletion controls, gentle pointers to human support.

### Personas & empathy map (visuals)
![Personas](research/personas.png)
![Empathy map](research/empathy_map.png)

### Empathy map (Riya)
| | |
|---|---|
| **Says** | "I'll stop scrolling after one more video." · "I'm so tired of screens." |
| **Thinks** | "I should be studying." · "Everyone else copes better." · "Another app won't help." |
| **Does** | Switches between study apps and social media; scrolls late at night; skips breaks. |
| **Feels** | Anxious, guilty, mentally foggy, restless. |
| **Pains** | Screen fatigue, poor sleep, pressure, guilt, notification overload. |
| **Gains** | Calm routine, sense of control, small wins, feeling understood. |

### Mood board (visual direction)
Keywords: *calm, soft, breathing space, leaves, early morning light, lavender, pastel blue, rounded shapes.* → Palette and rounded UI in [Section 12](#12-design-system--accessibility). 

![Mood board](research/mood_board.png)

---

## 6. Behaviour-change design
| Concept | How it appears in MindPatch |
|---|---|
| **Prompts / nudges** (Fogg, 2009) | Gentle reminders and suggestions with a "Why this?" reason; never forced; always skippable. |
| **Habit loop** (cue → routine → reward) | Cue: mood/screen check-in or reminder → Routine: short break/journal → Reward: leaf badge + streak. |
| **Positive reinforcement** | Celebratory but calm animations; encouraging copy ("Resting counts too"). |
| **Forgiving streaks** (design decision) | One rest-day token per week so a missed day doesn't erase progress or cause guilt. |
| **Autonomy** | Users choose, snooze, swap or skip any suggestion; reminders wait while the user is busy. |
| **Calm technology** (Case, 2015) / low cognitive load | One primary action per screen; ≤5 choices at once; minimalist layout. |

---

## 7. Ideation (SCAMPER)
| Letter | Idea | Result in MindPatch |
|---|---|---|
| **S**ubstitute | Replace "screen-time limits" with *self-awareness* and optional breaks | Planner suggests, never blocks |
| **C**ombine | Combine mood tracking + screen time + schedule | Context-aware AI planner |
| **A**dapt | Adapt Forest-style visual rewards and Reflectly-style prompts | Leaf badges; "three good things" |
| **M**odify | Make streaks forgiving; make colours softer | Rest-day token; pastel palette |
| **P**ut to other use | Use the mood slider as a quick check-in *and* as planner input | Single input feeds several features |
| **E**liminate | Remove clutter, ads, rankings and social comparison | Private, calm, minimal UI |
| **R**everse | Instead of the app demanding attention, it waits until the user is free | "Remind after busy time ends" rule |

![Mind map](docs/mind_map.png)

---

## 8. Features
| # | Feature (brief) | What it does in the prototype |
|---|---|---|
| 1 | **Mood Logger** | 5-step emoji slider with text labels + colour cues; optional note; low-mood banner points to support |
| 2 | **Screen-Time Dashboard** | Manual input (steppers + quick chips), daily total vs 120-min goal, 7-day chart; *auto-sync is future work* |
| 3 | **AI Detox Planner** | Rule-based break suggestion with a visible reason; honours busy times; adapts after 5 days (simulated) |
| 4 | **Gratitude Journal** | "Three good things", colour tags and stickers for a soft visual journal |
| 5 | **Habit Tracker + Rewards** | Goals, streaks with a rest-day token, leaf badges (Seedling / Sprout / Sapling) |
| 6 | **Wellness Tips** | Daily tips and simulated nudges/notifications |
| – | **Support & Privacy** | Human-support pointers, export and delete controls |

---

## 9. App flow & navigation
**Main loop:** `Home → Mood → Screen Time → Plan → Break → Habits`

**Bottom bar (5 items, with text labels):** Home · Mood · Plan · Journal · Habits.
**From Home:** Screen Time and Wellness Tips.
**Safety path:** Mood 1–2 → *Support options*.

```mermaid
flowchart LR
  A[Welcome + consent] --> B[Onboarding]
  B --> C[Home]
  C --> D[Mood logger]
  D --> E[Screen-time input]
  E --> F[AI detox planner]
  F --> G[Break session]
  G --> H[Habits and badges]
  C --> I[Wellness tips]
  C --> J[Gratitude journal]
  D -- mood 1 or 2 --> K[Support options]
  F -- different break --> F
```

---

## 10. Wireframes & prototype
- **Low-fidelity wireframes** (12 frames + user journey + user flow): [PASTE FIGMA WIREFRAMES LINK]
- **High-fidelity clickable prototype:** [PASTE FIGMA PROTOTYPE LINK]
- **User journey map:** ![User journey](docs/user_journey.png)

### Screenshots
| Home | Mood | Screen time |
|---|---|---|
| ![Home](screenshots/01_home.png) | ![Mood](screenshots/02_mood.png) | ![Screen time](screenshots/03_screentime.png) |

| Planner | Journal | Habits |
|---|---|---|
| ![Planner](screenshots/04_planner.png) | ![Journal](screenshots/05_journal.png) | ![Habits](screenshots/06_habits.png) |

*(Optional extra screenshots: `07_break.png`, `08_tips.png`, `09_support.png`, `10_nudges.png`.)*

---

## 11. AI logic (simulated)
**The "AI" is a transparent rule engine. No machine-learning model is trained and no real personal data is used.**

### Inputs
Mood (1–5) · Screen time (minutes today) · Current time · Busy window (from/until) · Routine pattern (log hours, skipped breaks).

### Rules
| Mood (1–5) | Screen time | Suggestion |
|---|---|---|
| 1–2 | Over 120 min | **20-min walk** (becomes a *wind-down* after 21:00) |
| 1–2 | 120 min or less | **5-min breathing break** |
| 3–5 | Over 240 min | **30-min offline block** |
| 3–5 | 121–240 min | **10-min stretch** |
| 3–5 | 120 min or less | **Gratitude prompt** |

Every suggestion shows a **"Why this?"** explanation. If the user is busy, the **reminder waits** until the busy period ends.

### Flowchart
```mermaid
flowchart TD
  S([Start: mood, screen minutes, time, busy window]) --> M{Mood 1 or 2?}
  M -- Yes --> L{Screen over 120 min?}
  L -- Yes --> W["20-min walk"]
  L -- No --> B["5-min breathing"]
  M -- No --> H{Screen over 240 min?}
  H -- Yes --> O["30-min offline block"]
  H -- No --> T{Screen over 120 min?}
  T -- Yes --> ST["10-min stretch"]
  T -- No --> G["Gratitude prompt"]
  W --> N{Time 21:00 or later?}
  N -- Yes --> WD["20-min wind-down"]
  N -- No --> R
  WD --> R
  B --> R
  O --> R
  ST --> R
  G --> R
  R{Currently busy?} -- Yes --> R1["Remind at end of busy period"]
  R -- No --> R2["Remind now"]
  R1 --> V["Save log: mood, screen, time, plan, completed"]
  R2 --> V
  V --> A{5+ days of logs?}
  A -- Yes --> AD["Adapt reminder time and break length"]
  A -- No --> E([End])
  AD --> E
```
*(Image version: [`ai_flowchart.png`](ai_flowchart.png), made in draw.io.)*

### Pseudocode
```text
INPUT mood, screen_minutes, current_time, busy_from, busy_until

IF mood <= 2 AND screen_minutes > 120:
    plan = "20-min walk"
ELSE IF mood <= 2:
    plan = "5-min breathing"
ELSE IF screen_minutes > 240:
    plan = "30-min offline block"
ELSE IF screen_minutes > 120:
    plan = "10-min stretch"
ELSE:
    plan = "gratitude prompt"

IF plan = "20-min walk" AND current_time >= 21:00:
    plan = "20-min wind-down"

IF mood = 1:
    SHOW support banner ("Talk to someone you trust")      # immediate safety net

IF busy_from <= current_time < busy_until:
    remind_at = busy_until
ELSE:
    remind_at = current_time

SAVE mood, screen_minutes, current_time, plan, completed

AFTER 5 days of logs:
    reminder_time = most common logging hour - 15 minutes
    IF average mood <= 2.5:
        shorten breaks and suggest talking to someone trusted
    IF one break type skipped 3 times:
        offer a different break
```

### Behaviour-based adaptation (simulated)
After **5 days** of logs the planner (a) moves the reminder to *most common logging hour − 15 min*, (b) shortens breaks and gently suggests talking to someone trusted if **average mood ≤ 2.5**, and (c) offers a different break after **3 skips** of the same type. This is simulated in [`Simulated_behaviour_log.csv`](Simulated_behaviour_log.csv) (imported into Google Sheets) — **simulated data, not real users**.

| Log column | Meaning |
|---|---|
| `day`, `date`, `time` | When the entry was logged |
| `mood` | 1–5 |
| `screen_minutes` | Manual input |
| `busy` | Whether a busy window applied |
| `plan` | Suggestion produced by the rules |
| `completed` | Yes / No / Skipped |
| `reminder_time` | When the reminder fired (after adaptation from day 6) |

### Contextual nudges (simulated notifications)
"Take a tech-free walk" · "5-minute breathing break?" · "Time for a stretch?" · "What went well today?" — each with **Start / Snooze / Skip**.

---

## 12. Design system & accessibility
**Palette (calm, soft):** Lavender `#6B5FB5` (primary, white text ≈ 5.3:1 contrast) · Lavender tint `#EDE9FB` · Pastel blue `#BFD9F2` · White `#FFFFFF` · Text `#2D2A4A` · Leaf green `#7BBF9A` · Reward accent `#F6D88B`.
**Mood scale:** `#7A86C9` · `#9FB4E0` · `#BFD9E8` · `#BFE3CF` · `#F6D88B` — always paired with words and faces.
**Type:** Nunito (fallback Inter); body 16 px; minimum 14 px.
**Shape:** rounded cards (20 px), pill buttons, soft shadows, generous white space.

**Accessibility choices**
- Text labels with every icon, emoji and colour (colour is never the only signal).
- Readable contrast (≥ 4.5:1 for text) and large tap targets (≥ 48 px).
- Minimalist layout, one primary action per screen, short copy.
- Reduce-motion and larger-text options (settings).
- No guilt-based or alarming language.

**UX heuristics applied (Nielsen, 1994):** visibility of system status (progress, timers, toasts) · user control (skip, snooze, swap, undo) · recognition over recall (visible labels) · error prevention (confirm before delete) · aesthetic & minimalist design.

---

## 13. Ethics, privacy & safety
- **Sensitive data:** mood and journal entries are sensitive. A real version needs **informed consent, minimal storage, encryption, easy export and deletion**. The prototype stores no real data.
- **Autonomy:** every suggestion can be skipped; the AI explains *why* it suggests something.
- **Not medical advice:** MindPatch does not diagnose or treat. Very low mood **points users to human support** (trusted person, local services).
- **No manipulative design:** no leaderboards, no social comparison, no guilt streak-loss, no ads.
- **Fairness & inclusion:** simple language, accessible visuals; thresholds are general defaults and users can change their goal; the rules do not assume every student has the same device access or schedule.
- **Transparency about the AI:** it is rule-based and simulated; no model training and no hidden profiling.
- **Future opt-in features** (sentiment analysis, wearables) would require explicit consent and a fresh privacy review.

---

## 14. Testing & iteration
> ⚠️ **Fill this section only with your real results.** Do not publish invented data.

**Method:** moderated usability test with **[2–3] peers/mentors** on the Figma prototype; think-aloud + observation + a Google Form feedback survey.
**Participants:** [P1: age/role], [P2], [P3] (anonymised; consent obtained).
**Tasks:** (1) log a mood, (2) enter screen time, (3) read and act on the planner suggestion, (4) save a gratitude entry, (5) find your streak/badge.

| Task | Completed? | Time / errors | Observation |
|---|---|---|---|
| 1. Log mood | [ ] | [ ] | [ ] |
| 2. Enter screen time | [ ] | [ ] | [ ] |
| 3. Understand planner suggestion | [ ] | [ ] | [ ] |
| 4. Save gratitude entry | [ ] | [ ] | [ ] |
| 5. Find streak / badge | [ ] | [ ] | [ ] |

**Structured feedback summary** (from Google Form): ease of use [ ]/5 · calmness of design [ ]/5 · clarity of AI reason [ ]/5 · privacy comfort [ ]/5 · quotes: "[ ]". Full anonymised responses: [`research/feedback_results.pdf`](research/feedback_results.pdf).

### Iterations (minimum two)
| # | Problem observed (evidence) | Change made | Before → After | Usability / ethical impact |
|---|---|---|---|---|
| 1 | [what testers struggled with] | [what you changed] | `iterations/before_1.png` → `iterations/after_1.png` | [e.g. fewer taps, clearer label] |
| 2 | [ ] | [ ] | `iterations/before_2.png` → `iterations/after_2.png` | [ ] |

**Reflection — what worked / what didn't:** [3–5 sentences]. **Ethical reflection:** [privacy comfort, tone of nudges, fairness, accessibility].

---

## 15. Intended impact & limitations
**Intended impact:** greater self-awareness, more regular breaks and calmer daily routines. **These effects have not been measured in this prototype.**

**Limitations**
- Prototype only: no real data, backend or account system.
- AI is rule-based and simulated; thresholds (especially 240 min) are design choices, not clinical.
- Screen time is manual (self-report can be inaccurate).
- Small, informal user test; personas come from secondary research.
- Not a substitute for professional mental-health care.

---

## 16. Future work
- User testing with a larger and more diverse student group
- Real screen-time sync (iOS Screen Time / Android Digital Wellbeing)
- Calendar integration for automatic busy blocks; wearable data (sleep, heart rate)
- Opt-in on-device sentiment analysis of journal text
- Localised support resources and languages
- Evaluate impact (pre/post well-being measures)

---

## 17. Repository structure
```text
IADAI-203-[STUDENT_ID]--[Your-Name]/
├── README.md
├── ai_flowchart.png
├── Simulated_behaviour_log.csv
├── screenshots/
│   ├── 01_home.png … 06_habits.png
├── wireframes/            # exported low-fi PNGs
├── prototype/             # exported hi-fi PNGs / PDF
├── iterations/            # before_1.png, after_1.png, before_2.png, after_2.png
├── research/              # empathy_map.png, personas.png, mood_board.png, survey_form.pdf
└── docs/                  # mind_map.png, scamper.png, user_journey.png
```

**How to view:** open the Figma prototype link (Present ▶) in a browser; use *Demo controls* (long-press the logo) to trigger each planner rule.

---

## 18. Tools
Figma (wireframes + prototype) · Canva (mood board, personas) · draw.io (flowchart) · Google Sheets (behaviour log) · Google Forms (feedback) · Miro/Canva (empathy map, personas) · GitHub (hosting)

---

## 19. References
- Case, A. (2015). *Calm Technology: Principles and Patterns for Non-Intrusive Design.* O'Reilly Media. (see also https://calmtech.com/)
- Fogg, B. J. (2009). A behavior model for persuasive design. In *Proceedings of the 4th International Conference on Persuasive Technology.* ACM.
- Hunt, M. G., Marx, R., Lipson, C., & Young, J. (2018). No more FOMO: Limiting social media decreases loneliness and depression. *Journal of Social and Clinical Psychology, 37*(10), 751–768.
- Nielsen, J. (1994). *10 usability heuristics for user interface design.* Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/
- Odgers, C. L., & Jensen, M. R. (2020). Annual research review: Adolescent mental health in the digital age: Facts, fears, and future directions. *Journal of Child Psychology and Psychiatry, 61*(3), 336–348. https://doi.org/10.1111/jcpp.13190
- Orben, A., & Przybylski, A. K. (2019). The association between adolescent well-being and digital technology use. *Nature Human Behaviour, 3*(2), 173–182. https://doi.org/10.1038/s41562-018-0506-1

> 📌 Check every reference on Google Scholar and read the papers you cite before you submit, so you can explain them in a viva.

---
<sub>Academic prototype. Not a medical product. If you are struggling, please reach out to someone you trust or a local support service.</sub>
