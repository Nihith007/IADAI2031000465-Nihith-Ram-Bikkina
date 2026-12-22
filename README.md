# IADAI2031000465-Nihith Ram Bikkina

# Candidate Name - Nihith Ram Bikkina

# Candidate Registration Number - 1000465

# CRS Name: Artificial Intelligence

# Course Name - Critical and Creative Thinking

# School name - Birla Open Minds International School, Kollur

# Summative Assessment

# MindPatch: AI-Assisted Digital Detox and Wellness Planner


## Overview
MindPatch is a prototype for students facing **screen fatigue and academic stress**. It helps them notice how mood and screen use interact, and suggests small, skippable breaks that fit their day. The "AI" is **rule-based and simulated** — no model is trained and no real user data is collected.


### 🔗 Project links
| Resource | Link |
|---|---|
| ▶️ **Figma prototype (hi-fi, clickable)** | [https://pony-east-43174066.figma.site/] |
| 🖼️ **Figma wireframes (low-fi)** | [https://www.figma.com/proto/1dY0DqUC4M2rpxucDf8nOs/MindPatch-%E2%80%93-Wireframes--Low-Fi-?node-id=2-155&t=IYhNIPuXR3ckznzT-0&scaling=min-zoom&content-scaling=fixed&page-id=1%3A4] |


### 📁 Files in this repository
| File / folder | What it contains |
|---|---|
| [`MindPatch_Research_and_Personas.pdf`](MindPatch_Research_and_Personas.pdf) | Full research, app analysis, personas, empathy map, mood board, user journey, SCAMPER and mind map |
| [`AI_Flowchart.png`](AI_Flowchart.png) | AI planner flowchart |
| [`Simulated Behaviour Log.csv`](Simulated%20Behaviour%20Log.csv) | Simulated 8-day behaviour log (not real users) |
| [`screenshots/`](screenshots) | Prototype screenshots |
| [`wireframes/`](wireframes) | Low-fidelity wireframe images |

---

## Table of contents
1. [Problem Statement](#1-problem-statement)
2. [Research Findings](#2-research-findings)
3. [Features](#3-features)
4. [App Flow and Navigation](#4-app-flow-and-navigation)
5. [AI Logic](#5-ai-logic)
6. [Screenshots](#6-screenshots)
7. [Pseudocode and Flowchart](#7-pseudocode-and-flowchart)
8. [Ethics and Accessibility](#8-ethics-and-accessibility)
9. [Testing and Iteration](#9-testing-and-iteration)
10. [Intended Impact](#10-intended-impact)
11. [Future Work](#11-future-work)
12. [Tools](#12-tools)
13. [References](#13-references)

---

## 1. Problem Statement
Students need a gentle, private way to notice how screen use and mood interact, and to take small breaks that fit their schedule.

**Target users:** school and college students (about 16–24) who study and socialise on screens, with deadlines, exams and late-night phone use.

**How Might We…**
- …help students notice the link between screen time and mood without feeling judged?
- …suggest breaks at moments when a student can actually take them?
- …build healthy routines that forgive missed days?
- …make an "AI" suggestion feel trustworthy and transparent rather than intrusive?

---

## 2. Research Findings
Secondary research shaped the design. Full details, app analysis, personas, empathy map, mood board, user journey and SCAMPER are in 📄 [`MindPatch_Research_and_Personas.pdf`](MindPatch_Research_and_Personas.pdf).

| # | Finding | Source | Design decision it drove |
|---|---|---|---|
| 1 | Reviews and large studies find **mixed and mostly small** associations between screen time and adolescent mental health; most evidence is correlational, so cause and effect cannot be separated. | Odgers & Jensen (2020) | **Balance, not bans.** No blame or alarm messaging; focus on self-awareness. |
| 2 | **Screen time alone is a crude measure** — type and context of use matter. Most wellness apps were not designed for adolescents. | Odgers & Jensen (2020) | Planner combines **screen time + mood + schedule**; designed specifically for students. |
| 3 | Technology use explained **less than 1% (about 0.4%)** of the variation in adolescent well-being in large national datasets. | Orben & Przybylski (2019) | Avoid over-claiming; thresholds are **soft, user-adjustable defaults**. |
| 4 | Undergraduates who **limited Facebook, Instagram and Snapchat** (about 10 minutes per platform per day) for three weeks showed **reductions in loneliness and depression**. | Hunt et al. (2018) | Supports **small, time-bound breaks** and a personal daily goal. |
| 5 | Behaviour happens when **motivation, ability and a prompt** come together; tiny actions raise ability. | Fogg (2009) | **5–30 minute breaks**; prompts timed **after busy periods**. |
| 6 | **Calm technology** should need minimal attention and inform without overwhelming. | Case (2015) | **Minimalist UI, gentle nudges, easy dismiss/snooze.** |

**App analysis (summary):** *Headspace* inspired the **breathing breaks**, *Forest* the **visual leaf rewards**, and *Reflectly* the **journal prompts**. None of them links mood and screen time to a suggested action — that is the gap MindPatch fills.

**Personas:** Riya (18, first-year, doom-scrolls when stressed), Sam (20, 7+ hours of screens, forgets breaks), Dev (17, exam stress, needs privacy). See the PDF for full personas and the empathy map.

> ℹ️ The 120-minute and 240-minute lines are **design defaults chosen for this prototype**, not clinical cut-offs. Users can change their daily goal in onboarding.

---

## 3. Features
All five compulsory features are prototyped, plus a sixth screen for tips.

| # | Feature | What it does in the prototype |
|---|---|---|
| 1 | **Mood Logger** | 5-step emoji slider with text labels and colour cues; optional note; low-mood banner points to support |
| 2 | **Screen-Time Dashboard** | Manual input (steppers and quick chips), daily total vs goal, 7-day chart; *auto-sync is future work* |
| 3 | **AI Detox Planner** | Rule-based break suggestion with a visible reason; honours busy times; adapts after 5 days (simulated) |
| 4 | **Gratitude Journal** | "Three good things", colour tags and stickers for a soft visual journal |
| 5 | **Habit Tracker with Rewards** | Goals, streaks with a rest-day token, leaf badges |
| 6 | **Wellness Tips** | Daily tips and simulated nudges / notifications |

---

## 4. App Flow and Navigation
**Main loop:** `Home → Mood → Screen Time → Plan → Break → Habits`

**Bottom bar (text labels under icons):** Home · Mood · Plan · Journal · Habits.
**From Home:** Screen Time and Wellness Tips.
**Safety path:** Mood 1–2 → Support options.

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

**Wireframes:** [https://www.figma.com/proto/1dY0DqUC4M2rpxucDf8nOs/MindPatch-%E2%80%93-Wireframes--Low-Fi-?node-id=2-155&t=IYhNIPuXR3ckznzT-0&scaling=min-zoom&content-scaling=fixed&page-id=1%3A4)]

---

## 5. AI Logic
**The "AI" is a transparent rule engine. No machine-learning model is trained.**

**Inputs:** mood (1–5) · screen time (minutes today) · current time · busy window · routine pattern (log hours, skipped breaks).

| Mood (1–5) | Screen time | Suggestion |
|---|---|---|
| 1–2 | Over 120 min | **20-min walk** (becomes a *wind-down* after 21:00) |
| 1–2 | 120 min or less | **5-min breathing break** |
| 3–5 | Over 240 min | **30-min offline block** |
| 3–5 | 121–240 min | **10-min stretch** |
| 3–5 | 120 min or less | **Gratitude prompt** |

- Every suggestion shows a **"Why this?"** reason.
- If the user is busy, the **reminder waits** until the busy period ends.
- If mood = 1, a **support banner** appears straight away.

**Behaviour-based adaptation (simulated).** After **5 days** of logs the planner:
1. moves the reminder to *most common logging hour − 15 minutes*;
2. shortens breaks and gently suggests talking to someone trusted if **average mood ≤ 2.5**;
3. offers a different break after **3 skips** of the same type.

This is simulated in [`Simulated Behaviour Log.csv`](Simulated%20Behaviour%20Log.csv) (**simulated data, not real users**). Example: the average mood over days 1–5 is 2.4, so from day 6 the reminder moves to 19:45 and breaks shorten; after three skipped stretches a different break is offered on day 8.

**Contextual nudges (simulated notifications):** "Take a tech-free walk" · "5-minute breathing break?" · "Time for a stretch?" · "What went well today?" — each with Start / Snooze / Skip.

---

## 6. Screenshots
<img width="985" height="868" alt="image" src="https://github.com/user-attachments/assets/c1a20b71-725c-49a9-b9ba-8a607f6ecea6" />
<img width="404" height="849" alt="image" src="https://github.com/user-attachments/assets/560370a6-2f90-4396-9a79-afe675b9d840" />
<img width="408" height="850" alt="image" src="https://github.com/user-attachments/assets/c73da196-3723-494f-98f9-d6039c9707d9" />
<img width="407" height="849" alt="image" src="https://github.com/user-attachments/assets/36da70d9-a21e-4f6a-82dd-99d0285c0751" />
<img width="411" height="854" alt="image" src="https://github.com/user-attachments/assets/c9c96920-2db3-4879-9597-24e897a01ced" />
<img width="409" height="846" alt="image" src="https://github.com/user-attachments/assets/d516a41a-2b6c-4b1e-b377-a11edd69e82c" />
<img width="413" height="848" alt="image" src="https://github.com/user-attachments/assets/4c1ea47b-4068-4ef4-bcf5-babb484d60ec" />



Interactive prototype: [https://pony-east-43174066.figma.site/] · Wireframes: [https://www.figma.com/proto/1dY0DqUC4M2rpxucDf8nOs/MindPatch-%E2%80%93-Wireframes--Low-Fi-?node-id=2-155&t=IYhNIPuXR3ckznzT-0&scaling=min-zoom&content-scaling=fixed&page-id=1%3A4]

---

## 7. Pseudocode and Flowchart

### Flowchart
![AI Planner flowchart](AI_Flowchart.png)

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
    SHOW support banner ("Talk to someone you trust")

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

---

## 8. Ethics and Accessibility

### Ethics, privacy and safety
- **Sensitive data:** mood and journal entries are sensitive. A real version needs **informed consent, minimal storage, encryption, easy export and deletion**. This prototype stores no real data.
- **Autonomy:** users can skip, snooze or swap any suggestion; the AI explains *why* it suggests something.
- **Not medical advice:** MindPatch does not diagnose or treat. Very low mood **points users to human support**.
- **No manipulative design:** no leaderboards, social comparison, guilt-based streak loss or ads.
- **Fairness and inclusion:** simple language and accessible visuals; thresholds are general defaults and users can change their goal.
- **Transparent AI:** rule-based and simulated; no hidden profiling.
- **Future opt-in features** (sentiment analysis, wearables) would need explicit consent and a new privacy review.

### Accessibility
- **Text labels** with every icon, emoji and colour — colour is never the only signal.
- **Readable contrast** (text at least 4.5:1; white text on the lavender primary is about 5.3:1) and **large tap targets** (48 px or more).
- **Minimalist layout**, one primary action per screen, short and gentle copy.
- **Calm palette:** lavender, white and pastel blue; rounded shapes; generous white space.
- Reduce-motion and larger-text options in settings.
- **UX heuristics applied (Nielsen, 1994):** visibility of system status, user control and freedom, recognition rather than recall, error prevention, aesthetic and minimalist design.

---

## 9. Testing and Iteration
> ⚠️ Fill this section with your **real** results only. Delete this note when done.

**Method:** usability test with **[2–3] peers/mentors** on the Figma prototype; think-aloud, observation and a Google Form feedback survey.
**Participants:** [P1: age/role], [P2], [P3] (anonymised; consent obtained).

| Task | Completed? | Errors / time | Observation |
|---|---|---|---|
| 1. Log mood | [ ] | [ ] | [ ] |
| 2. Enter screen time | [ ] | [ ] | [ ] |
| 3. Understand planner suggestion | [ ] | [ ] | [ ] |
| 4. Save gratitude entry | [ ] | [ ] | [ ] |
| 5. Find streak / badge | [ ] | [ ] | [ ] |

**Feedback summary:** ease of use [ ]/5 · calmness of design [ ]/5 · clarity of AI reason [ ]/5 · privacy comfort [ ]/5 · quote: "[ ]".

| # | Problem observed | Change made | Before → After | Impact |
|---|---|---|---|---|
| 1 | [ ] | [ ] | `iterations/before_1.png` → `iterations/after_1.png` | [ ] |
| 2 | [ ] | [ ] | `iterations/before_2.png` → `iterations/after_2.png` | [ ] |

**Reflection:** [what worked / what did not; ethical reflection on privacy, tone and fairness].

---

## 10. Intended Impact
Greater self-awareness, more regular breaks and calmer daily routines. **These effects have not been measured in this prototype.**

**Limitations:** prototype only (no backend or real data); simulated AI; thresholds are design choices; screen time is self-reported; informal user test; not a substitute for professional care.

---

## 11. Future Work
- User testing with a larger and more diverse group of students
- Real screen-time sync (phone digital-wellbeing data)
- Calendar and wearable integration for busy times and sleep
- Opt-in sentiment analysis of journal text, with explicit consent
- Localised support resources and languages
- Measuring real impact with before/after well-being measures

---

## 12. Tools
Figma (wireframes and prototype) · Canva (mood board, personas) · draw.io / Graphviz (flowchart) · Google Sheets (behaviour log) · Google Forms (feedback) · GitHub (hosting)

---

## 13. References
- Case, A. (2015). *Calm Technology: Principles and Patterns for Non-Intrusive Design.* O'Reilly Media.
- Fogg, B. J. (2009). A behavior model for persuasive design. In *Proceedings of the 4th International Conference on Persuasive Technology.* ACM.
- Hunt, M. G., Marx, R., Lipson, C., & Young, J. (2018). No more FOMO: Limiting social media decreases loneliness and depression. *Journal of Social and Clinical Psychology, 37*(10), 751–768.
- Nielsen, J. (1994). *10 usability heuristics for user interface design.* Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/
- Odgers, C. L., & Jensen, M. R. (2020). Annual research review: Adolescent mental health in the digital age: Facts, fears, and future directions. *Journal of Child Psychology and Psychiatry, 61*(3), 336–348. https://doi.org/10.1111/jcpp.13190
- Orben, A., & Przybylski, A. K. (2019). The association between adolescent well-being and digital technology use. *Nature Human Behaviour, 3*(2), 173–182. https://doi.org/10.1038/s41562-018-0506-1

---
<sub>Academic prototype. Not a medical product. If you are struggling, please reach out to someone you trust or a local support service.</sub>

---
<sub>Academic prototype. Not a medical product. If you are struggling, please reach out to someone you trust or a local support service.</sub>
