<div align="center">

# Sādhya Siddhi · साध्य सिद्धि

### When you can't do it all, achieve what matters most.

**An AI agent for feasibility-aware academic workload triage.**
Submission for **AgentX 2026** (AI Academia) · Problem statement: *The Campus Companion Agent*

[![Live prototype](https://img.shields.io/badge/Live%20prototype-open-2B6C60?style=for-the-badge)](https://vidur-2007.github.io/sadhya-siddhi/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Canvas%202D-101A2C?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

<img src="docs/screens/intro-3-windows.jpg" alt="The intro's radar chapter: grains of time orbit an hourglass while the extension window glows gold" width="900">

</div>

---

A student has a database exam and an OS assignment due Friday, and a placement test on Saturday. Doing all three properly takes **20 hours**. They have **14**. No timetable can fix that; something has to give.

Sādhya Siddhi doesn't pretend to create time. It detects the shortfall early, finds the decisions that have a deadline of their own (like the last moment to ask for an extension), protects what can't be recovered later, and turns the student's chosen plan into actions they approve. If the plan depends on someone else and that falls through, it switches to the fallback in time.

The name is Sanskrit: *sādhya* is what can be achieved, *siddhi* is achieving it.

## Deliverables

| | Item | Link |
|---|---|---|
| 🌐 | Live prototype (demo data, runs in the browser) | [vidur-2007.github.io/sadhya-siddhi](https://vidur-2007.github.io/sadhya-siddhi/) |
| 📊 | Submission deck (10 slides, PDF) | [`Sadhya_Siddhi_AgentX_2026.pdf`](Sadhya_Siddhi_AgentX_2026.pdf) |
| 💻 | Source code | [github.com/Vidur-2007/sadhya-siddhi](https://github.com/Vidur-2007/sadhya-siddhi) |

## The challenge

AgentX 2026 asked for **a campus companion agent**: an AI agent that helps a student reach a goal by understanding it, planning, using tools and data, taking actions (not just answering), and staying safe. Entries are judged on originality (25), real problem and usefulness (25), clarity of how the agent works (20), feasibility (15) and quality of presentation (15).

### What the guide asks for, and where it is

| # | The agent must… | In Sādhya Siddhi | Where to see it |
|---|---|---|---|
| 1 | Understand the student's goal | The goal *"I'm behind in two subjects and my placement test is close. Help me get through this week"* becomes three tasks with deadlines, hour ranges, second chances and stakes | Slide 3 · Tasks screen |
| 2 | Plan | A solver builds 2–3 plans that fit the real free hours, each with its conditions, risks and fallback | Slide 6 · Plans screen |
| 3 | Use tools and data | Notices, email, calendar, portal exports and forwarded WhatsApp messages; a constraint solver checks the hours | Slide 5 · Inbox, Calendar |
| 4 | Take actions | Drafts the extension email, blocks study time, builds checklists, watches the cutoff and replans | Slide 7 · Approvals and actions |
| 5 | Stay safe and keep the student in control | Three action tiers, sources on every date, conflict checks, undo, an audit log, wellbeing limits | Slide 9 · Privacy, Wellbeing |

### Submission requirements

| Requirement | Status |
|---|---|
| Individual entry | ✅ Vidur Bandaru, Chaitanya Bharathi Institute of Technology (CBIT) |
| PDF or PPT, 6–10 slides | ✅ 10-slide PDF |
| Title, problem, agent idea, workflow, tools, example, impact, risks, future scope, summary | ✅ One slide each, in the guide's order |
| Working model | Optional in the guide; a working prototype on demo data is included |

---

## Table of contents

1. [The problem](#1-the-problem)
2. [The approach](#2-the-approach)
3. [Features](#3-features)
4. [How the agent decides](#4-how-the-agent-decides)
5. [The demo scenario](#5-the-demo-scenario)
6. [Architecture](#6-architecture)
7. [Tech stack](#7-tech-stack)
8. [Screenshots](#8-screenshots)
9. [Run it locally and deploy](#9-run-it-locally-and-deploy)
10. [Demo walkthrough](#10-demo-walkthrough)
11. [Privacy, safety and responsible AI](#11-privacy-safety-and-responsible-ai)
12. [Evaluation plan](#12-evaluation-plan)
13. [Limitations](#13-limitations)
14. [Repository structure](#14-repository-structure)
15. [Future scope](#15-future-scope)
16. [AI tools used](#16-ai-tools-used)

---

## 1. The problem

Students don't only need to know what is due. In a crunch week they need help deciding **what to do when they can't do everything**, and they need that help while there is still time to act on it.

Three things make this hard:

- **Scattered information.** Deadlines arrive through WhatsApp groups, email, the college portal, notice boards and calendars, and they sometimes disagree.
- **Over capacity.** A perfect timetable still leaves hours uncovered. Planners that only arrange tasks hide the real problem.
- **Chances that close.** A missed test may have no retake. A late extension request may be refused. The decision that would have prevented the crisis often had its own, earlier deadline.

> **The hidden problem:** students can miss the earlier decision that would have prevented the deadline crisis.

The scenario used throughout (a third-year student, a database exam, an OS assignment and a placement test in one week) is an **illustrative persona**, not survey data.

## 2. The approach

A planner sorts **tasks** by due date. Sādhya Siddhi's **Recovery Window Radar** sorts **decisions** by what is lost if you wait.

The agent works in four stages and eight steps, coordinated by a supervisor:

```mermaid
flowchart LR
  subgraph U[Understand]
    I[1 Intake] --> W[2 Workload]
  end
  subgraph E[Evaluate]
    R[3 Recoverability] --> P[4 Planner]
  end
  subgraph D[Decide]
    V[5 Verifier] --> A[6 Student approval]
  end
  subgraph X[Act and monitor]
    EX[7 Execution] --> M[8 Monitor]
  end
  W --> R
  P --> V
  A --> EX
  M -. estimate, deadline or approval changed .-> P
```

Design principles:

- **The language model interprets; deterministic code checks.** No hour calculation is left to a model.
- **Nothing is sent without approval.** The agent drafts and monitors on its own; sending, submitting and cancelling wait for the student.
- **Every date has a source and a confidence level.** Conflicts are shown, never resolved silently.
- **Plans are honest about uncertainty.** A plan that depends on someone else says so, names its cutoff and carries a fallback.
- **The student's own priorities break ties**, not the agent's.

## 3. Features

### Core loop

| Stage | What happens |
|---|---|
| Detect | Compares hours needed with free hours before each deadline and raises an alert while options remain |
| Radar | Lists every window (deadlines and decision cutoffs), its second chance, stakes and cost of loss, and ranks them |
| Plan | Builds plans for several objectives; shows hours, what is left incomplete, what is at risk, conditions and confidence |
| Approve | The student picks, edits or rejects; rejecting asks which constraint is wrong |
| Act | Drafts the extension request, blocks study time in free slots, builds checklists |
| Monitor | Watches the cutoff; with no reply, sends the task back to the Planner and offers Plan B |

### The 500-feature catalogue

The prototype includes a searchable catalogue of all 500 planned features (*Under the hood → Feature catalogue*). Each feature has a code (F001–F500), a screen, and one of three levels. **Open** jumps to the feature on its screen and highlights it.

| Level | Count | Meaning |
|---|---|---|
| Working | 363 | Real logic and real state changes on demo data |
| Simulated | 125 | Visible and clickable; the AI or account-integration step is faked |
| Roadmap | 12 | Listed only; not in the prototype |

<details>
<summary>Feature counts by category (25 categories × 20 features)</summary>

| # | Category | Working | Simulated | Roadmap |
|---|---|---:|---:|---:|
| 1 | Smart task management | 19 | 1 | 0 |
| 2 | Deadline intelligence | 16 | 4 | 0 |
| 3 | Academic workload estimation | 17 | 3 | 0 |
| 4 | Calendar and availability | 18 | 2 | 0 |
| 5 | Feasibility engine | 19 | 1 | 0 |
| 6 | Irrecoverability-based prioritisation | 20 | 0 | 0 |
| 7 | Trade-off planning | 20 | 0 | 0 |
| 8 | What-if simulation | 20 | 0 | 0 |
| 9 | Agentic execution | 20 | 0 | 0 |
| 10 | Email and communication | 9 | 11 | 0 |
| 11 | Study assistance | 0 | 20 | 0 |
| 12 | Academic performance intelligence | 18 | 2 | 0 |
| 13 | Placement preparation | 20 | 0 | 0 |
| 14 | Personal productivity | 6 | 14 | 0 |
| 15 | Dynamic replanning | 20 | 0 | 0 |
| 16 | Notifications and reminders | 20 | 0 | 0 |
| 17 | Collaboration and group projects | 1 | 19 | 0 |
| 18 | Campus information intelligence | 5 | 15 | 0 |
| 19 | Risk detection and prevention | 20 | 0 | 0 |
| 20 | Student wellbeing and workload balance | 20 | 0 | 0 |
| 21 | Personalisation and learning | 7 | 13 | 0 |
| 22 | Analytics and reporting | 6 | 14 | 0 |
| 23 | Privacy, safety and permissions | 19 | 0 | 1 |
| 24 | Advanced AI and agentic features | 20 | 0 | 0 |
| 25 | Future scope and innovative features | 3 | 6 | 11 |
| | **Total** | **363** | **125** | **12** |

</details>

### Screens in the prototype

| Group | Screens |
|---|---|
| Decide | Dashboard · Radar · Plans · Simulate |
| Act | Approvals and actions · Calendar · Inbox |
| Know | Tasks · Academics · Placement · Study · Campus · Team |
| Me | Wellbeing · Insights · Notifications · Settings · Privacy |
| Under the hood | Agent trace · Feature catalogue · Roadmap |

Plus a five-chapter scroll intro, a seven-step guided demo, a demo clock, and ⌘K / Ctrl+K search across screens, tasks and features.

## 4. How the agent decides

### 4.1 The Recovery Window Radar

A **window** is the last moment an action still keeps an option open: asking for an extension, starting early enough to finish, or sitting a test that has no retake. For each window the radar shows:

| Field | Example (OS extension request) |
|---|---|
| Closes | Thu 12:00 |
| Time left | 16 h from Wednesday 20:00 |
| Second chance | None once it closes |
| Stakes | Room to protect the exam and the placement test |
| Cost of loss | High |
| Student's value | 4 of 5 |
| Next step | Send the request before the cutoff |

**Ranking rule** (shown on screen, with no hidden weights):

1. Windows closing within 48 hours come first.
2. Among them, protect what costs most to lose: no second chance and high value to the student.
3. A quick, minor action never displaces it.
4. Ties go to the student's stated priority order, which they can change.
5. Uncertain estimates are shown as ranges.

### 4.2 How plans are scored

Each task has levels of effort (for the OS assignment: 2 h essential, 4 h core, 6 h full).

```text
weight(task)  = student's value (1–5) × (1 if no second chance, 0.5 if there is one)
level value   = full 1.0 · core ≈ 0.7–0.8 · essential ≈ 0.4–0.5 · skipped −1
plan score    = Σ weight(task) × level value(hours given to that task)
```

The level values used in the prototype:

| Task | Skipped | Essential | Core | Full |
|---|---:|---:|---:|---:|
| Database exam (4 / 6 / 8 h) | −1 | 0.4 | 0.7 | 1.0 |
| OS assignment (2 / 4 / 6 h) | −1 | 0.5 | 0.8 | 1.0 |
| Placement test (– / 4 / 6 h) | −1 | – | 0.75 | 1.0 |

With an approved extension, OS done after Friday counts as full. The solver enumerates every combination of levels and keeps the highest score that satisfies the constraints:

- database + OS hours ≤ free hours before Friday's exam (10)
- all hours ≤ free hours before Saturday 10:00 (14)
- no all-night blocks; protected sleep and meals are already removed from free time
- an extension plan is allowed only while the request can still be sent or has been approved

**Worked example** (default values: database 5, placement 5, OS 3, so weights 5, 5 and 1.5):

| Plan | Database | OS now | Placement | Needs extension | Score |
|---|---:|---:|---:|---|---:|
| **A** · ask for OS extension | 8 | 0 | 6 | Yes | **11.5** (if approved) |
| **B** · submit partial OS | 8 | 2 | 4 | No | **9.5** |
| **C** · finish OS | 4 | 6 | 4 | No | **7.25** |

Plan A is recommended because it protects both tasks that have no second chance, **but it succeeds only if the extension is approved by Thursday 12:00**. The agent doesn't estimate approval odds; it doesn't need to. The cutoff decides:

| Outcome | Response |
|---|---|
| Extension approved | Keep Plan A; schedule 6 h of OS before Monday |
| Extension refused | Offer Plan B for approval at once |
| No reply by Thu 12:00 | Monitor offers Plan B for approval |
| Fewer free hours, or a task takes longer | Recalculate all plans; show what changed |

Other objectives (*minimum risk, maximum marks, placement-focused, deadline-focused, sleep-protected, minimum effort, preserve all deadlines, least recoverable loss*) change the weights or the constraints and are one click away on the Plans screen.

### 4.3 The Verifier

Before a plan can be chosen, the Verifier checks:

- hours before Friday ≤ free hours before Friday
- total hours ≤ free hours in the window
- no all-night study blocks
- every task has a confirmed source
- an extension is still possible or already approved
- nothing is sent without approval

A plan that fails any check can't be chosen; the student sees which check failed.

### 4.4 Reading notices

Pasted text (a notice, an email or a forwarded WhatsApp message) is parsed for the date, time, task type, subject, hours and second-chance phrases (*late*, *per day*, *extension*, *no retest*). Each result carries:

- a **confidence** level: High if the date and the task type are explicit, Medium if one is inferred, Low otherwise
- its **source rank**: official notice > instructor email > student entry > forwarded message
- any **conflict** with an existing task. The demo includes a forwarded message that moves the placement test to Sunday; the official notice says Saturday, and the agent asks rather than choosing.

### 4.5 Which part does what

| Job | In the proposed system | In this prototype |
|---|---|---|
| Read notices and screenshots | Vision-language model + OCR | Rule-based text parser on pasted text |
| Explain trade-offs, draft messages | LLM with tool calling | Templates |
| Fit hours to deadlines | Google OR-Tools CP-SAT | Exhaustive search over effort levels |
| Rank windows, verify plans | Deterministic rules | The same deterministic rules |
| Coordinate the steps | LangGraph supervisor | A fixed ten-step pipeline with a visible trace |

## 5. The demo scenario

The whole prototype runs on one fixed scenario, so the same clicks always give the same result. The demo clock starts at **Wednesday 9 December 2026, 20:00**.

| Item | Detail |
|---|---|
| Database exam | Fri 11 Dec, 10:00 · 4 / 6 / 8 h · no retest |
| OS assignment | Fri 11 Dec, 23:59 · 2 / 4 / 6 h · late costs 1 mark a day · extension on request until Thu 12:00 |
| Placement test | Sat 12 Dec, 10:00 · 4 / 6 h · no retake known |
| Free time | 10 h before Friday's exam, 4 h after it · 14 h in total |
| Needed | 8 + 6 + 6 = 20 h · shortfall −6 h |
| If the extension is approved | OS due Monday, with 6 extra free hours by then |

Also seeded: four notices (including the Saturday-versus-Sunday conflict), five emails, a week of classes and labs, marks and attendance for five subjects, two placement drives, a group project with three teammates, and six weeks of history for the insights.

## 6. Architecture

### This prototype

One self-contained `index.html`, about 180 KB, with no build step and no backend.

```mermaid
flowchart TB
  subgraph Browser
    IN[Intro: Canvas 2D particle story] --> APP
    subgraph APP[App]
      ST[(State: seed scenario + localStorage)]
      LG[Logic: feasibility · radar · solver · verifier · extraction · scenarios]
      VW[Views: 21 screens rendered from state]
      EV[Events: approvals · undo · clock · monitor]
      ST --> LG --> VW
      EV --> ST
    end
  end
  FONTS[Google Fonts] -.-> Browser
```

Key decisions:

- **Single file**, so it can be hosted anywhere (GitHub Pages, Vercel, Netlify) and opened offline (the fonts fall back to system fonts).
- **Deterministic seed**, so a judge sees the same story every time; *Reset the whole demo* restores it.
- **State in `localStorage`**, so changes survive a reload in the same browser and reach nobody else.
- **Particles bucketed by colour**, so the intro draws about 6,500 moving grains, 6,000 background stars and 320 sparks at 60 fps on a laptop (about 2,600 grains on a phone).

### Proposed production system

| Layer | Technologies | Role |
|---|---|---|
| Interface | Next.js · TypeScript · Tailwind CSS · shadcn/ui · Framer Motion | Uploads, dashboard, plan cards, approvals |
| Agent orchestration | LangGraph supervisor · reasoning LLM (OpenAI API) · tool calling | Routes steps, explains trade-offs, pauses for approval |
| Intelligence | Vision-language model · OCR · LlamaIndex · verifier rules | Reads screenshots and PDFs, so portals without an API still work |
| Optimisation | Google OR-Tools CP-SAT · deadline rules | Checks time, deadlines and dependencies |
| Data and integrations | FastAPI · Pydantic · WebSockets · PostgreSQL · Redis · Celery · Gmail API · Google Calendar API · MCP · OAuth 2.0 | Direct: Calendar, Gmail. Uploaded: notices, portal exports. Forwarded: WhatsApp text or screenshots |
| Phase 2 | pgvector and agentic RAG · Neo4j and GraphRAG · XGBoost or LightGBM · LangSmith and RAGAS · Docker · Vercel · Cloud Run | Retrieval, learned estimates, evaluation, deployment |

**First version:** uploads, Google Calendar, the solver and copyable drafts. Email monitoring and portal integration come later.

## 7. Tech stack

| Area | Prototype |
|---|---|
| Markup and styles | HTML5, CSS (custom properties, grid, flexbox), no framework |
| Logic | Vanilla JavaScript (ES2020) |
| Graphics | Canvas 2D for the intro; inline SVG and CSS bars for charts |
| Fonts | Instrument Serif, Manrope, Inter, Noto Sans Devanagari (Google Fonts) |
| Storage | `localStorage` (one browser only) |
| Hosting | GitHub Pages |
| Testing | Checked with Playwright: every screen loads, the guided demo and the main actions run, no console errors, no sideways scrolling at 390 px |

## 8. Screenshots

### Intro

| Twenty hours of work, fourteen of time | Some chances close for good |
|---|---|
| <img src="docs/screens/intro-2-time.jpg" alt="Intro chapter 2: grains fill an hourglass and the overflow spills out in red"> | <img src="docs/screens/intro-3-windows.jpg" alt="Intro chapter 3: a radar sweeps around the hourglass"> |
| **Choose what to protect** | **You approve. It acts.** |
| <img src="docs/screens/intro-4-choose.jpg" alt="Intro chapter 4: grains regroup into Plans A, B and C"> | <img src="docs/screens/intro-5-act.jpg" alt="Intro chapter 5: a phone shows the extension draft notification"> |

### The app

| Dashboard | Recovery Window Radar |
|---|---|
| <img src="docs/screens/dashboard.jpg" alt="Dashboard with the shortfall alert, tiles and radar"> | <img src="docs/screens/radar.jpg" alt="Radar timeline and ranked windows table"> |
| **Plans** | **Approvals and agent trace** |
| <img src="docs/screens/plans.jpg" alt="Plans A, B and C with hour bars"> | <img src="docs/screens/actions.jpg" alt="Extension email approval and the agent trace"> |
| **What-if: extension refused** | **Inbox: a conflicting forwarded message** |
| <img src="docs/screens/simulate.jpg" alt="Simulation showing the switch to Plan B"> | <img src="docs/screens/inbox.jpg" alt="Extraction result flagging a conflict with the official notice"> |
| **Calendar** | **Feature catalogue** |
| <img src="docs/screens/calendar.jpg" alt="Week view with classes, free slots and exams"> | <img src="docs/screens/features.jpg" alt="Searchable catalogue of all 500 features"> |

### Phone

<p>
<img src="docs/screens/mobile-dashboard.jpg" alt="Dashboard on a phone" width="260">
<img src="docs/screens/mobile-plans.jpg" alt="Plans on a phone" width="260">
</p>

## 9. Run it locally and deploy

No install, no build, no keys.

```bash
git clone https://github.com/Vidur-2007/sadhya-siddhi.git
cd sadhya-siddhi

# Either open the file directly
open index.html            # macOS  (Windows: start index.html · Linux: xdg-open index.html)

# or serve it, which is closer to how it runs online
python3 -m http.server 8000
# then visit http://localhost:8000
```

**GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root.

**Vercel:** Add New → Project → import this repository → Framework preset *Other*, no build command, output directory `.` → Deploy.

**Troubleshooting**

| Symptom | Fix |
|---|---|
| The intro is blank | Check that JavaScript is enabled; with *reduce motion* on, the grains stop drifting but the story still scrolls |
| The demo is in a strange state | Settings → *Reset the whole demo*, or the clock menu → *Reset* |
| Copy or Print does nothing | Some embedded viewers block the clipboard and printing; open the live link directly |

## 10. Demo walkthrough

About 90 seconds. Open the live link and click **Start the 90-second demo**, or follow along by hand:

| Step | Screen | What to watch |
|---|---|---|
| 1 | Dashboard | 20 h needed, 14 h free, −6 h, and a live countdown to the extension cutoff |
| 2 | Radar | The extension request closes first; the exam and the test have no second chance |
| 3 | Plans | Plan A protects both, depends on the extension, and names Plan B as its fallback |
| 4 | Approvals | Approve the extension email and the study blocks; both go to the action history with undo |
| 5 | Clock → Thu 12:00 | No reply: the Monitor sends the task back to the Planner |
| 6 | Approvals | Approve Plan B; the calendar updates |
| 7 | Agent trace | Ten steps type themselves out, with the Verifier's checks |

Then try:

- **Simulate** → *Extension request refused*, *OS takes twice as long*, *Cut sleep by 2 hours* (the agent advises against it)
- **Inbox** → paste *"Hackathon registration closes Tuesday 15 Dec, 6 pm. Late entries not accepted."*
- **Tasks** → type *"OS lab record due Monday 3h"* in Quick add
- **Wellbeing** → *I'm overwhelmed* switches every plan to the essential level
- **⌘K / Ctrl+K** → search any of the 500 features and jump to it

## 11. Privacy, safety and responsible AI

**In this prototype**

- No account, no login, no server. State stays in your browser's `localStorage` and can be cleared from Settings.
- No network calls except loading Google Fonts.
- Gmail, Google Calendar, the college portal and the LMS are **toggles that load sample data**. Every screen says *Prototype · demo data*.
- "Sending" an email only marks it sent in the app and copies the text for your own email app.

**In the agent's design**

| Tier | Actions |
|---|---|
| Automatic | Detect, draft, monitor, remind |
| Needs approval | Send, submit, cancel, create calendar events, delete tasks |
| Never | Pay, apply for jobs on the student's behalf, impersonate the student |

| Risk | Safeguard |
|---|---|
| Wrong or outdated deadline | Shows the source and asks the student to confirm |
| Conflicting dates | Official notice outranks instructor email, student entry and forwarded message; asks on conflict |
| Poor time estimate | Editable ranges; actual hours improve later estimates |
| Extension refused or ignored | Never assumes approval; offers the fallback at the cutoff |
| Wrong recovery window | Shows how the cutoff was set; the student confirms or changes it |
| Unwanted action | Drafts only until approved; every action is logged and can be undone |
| Bias towards marks or jobs | The student sets what matters and can override rankings |
| Exposure of personal data | Opt-in access; WhatsApp is never read directly, only what the student forwards; delete anytime |
| Overload or distress | No all-night plans; reduced-workload mode; suggests a trusted person or campus counselling |

**Limit:** it cannot create time or guarantee an extension, marks or a placement. If no plan fits, it says so and shows what remains.

## 12. Evaluation plan

A proposed small usability pilot: **20 students over 4 weeks**. No results yet.

| Metric | Definition |
|---|---|
| Recovery action rate (primary) | Recovery opportunities acted on before the cutoff ÷ all detected opportunities |
| Opportunity preservation rate | At-risk options preserved ÷ all at-risk options |
| Fallback success | Times Plan B worked when Plan A was refused or late |
| Estimate error | Gap between estimated and actual hours |
| Plan reliability | Approved plans that stayed feasible in practice |

Baseline: the same students' last two crunch weeks without the agent. Success thresholds are set before the pilot starts.

## 13. Limitations

- The prototype runs on **one illustrative scenario**. It shows the decision logic working; it doesn't show accuracy on real students' data.
- **No language model runs in the prototype.** Extraction is rule-based on pasted text; drafts come from templates. The proposed system uses a vision-language model and an LLM for these steps.
- **Integrations are simulated.** Nothing connects to a real calendar, inbox or portal.
- The plan scores depend on **level values chosen for the prototype**. Students can change their values and priority order, but the level values themselves need testing in the pilot.
- **No user research yet.** The problem is argued from the scenario, not from survey or interview data.
- Data lives in one browser; there is no sync between devices.

## 14. Repository structure

```text
sadhya-siddhi/
├── index.html                       # the whole app: intro, 21 screens, logic, 500-feature catalogue
├── Sadhya_Siddhi_AgentX_2026.pdf    # 10-slide submission deck
├── README.md                        # this file
└── docs/
    └── screens/                     # screenshots used in this README
        ├── intro-0-title.jpg … intro-5-act.jpg
        ├── dashboard.jpg  radar.jpg  plans.jpg  actions.jpg
        ├── simulate.jpg   inbox.jpg  calendar.jpg  agents.jpg  features.jpg
        └── mobile-dashboard.jpg  mobile-plans.jpg
```

Inside `index.html`, the script is organised in order: feature data → seed scenario and logic (feasibility, radar, solver, verifier, extraction) → views (one function per screen) → intro animation → router, events, guided demo and search.

## 15. Future scope

| Next | Why |
|---|---|
| Early semester radar | Warn students weeks before deadlines pile up, using the semester calendar |
| Regional languages and voice | Make planning easier for more students |
| College portal integration | Pull official timetables and notices with permission |
| Real extraction | Vision-language model and OCR for notice photos, PDFs and screenshots |
| Calendar and email, for real | Create events and watch for replies through Google APIs with OAuth |
| The pilot | Measure the metrics in section 12 against the baseline |

## 16. AI tools used

AgentX allows AI tools as long as the work reflects the participant's own thinking. AI assistants (Claude and ChatGPT) were used to review drafts of the deck, write and test the prototype's code, and draft this README. The problem framing, the scenario, the choices about what to include and what to leave out, and the final review are the author's.

---

<div align="center">

**Sādhya Siddhi · साध्य सिद्धि** · AgentX 2026 · Vidur Bandaru, CBIT

🌐 Live prototype: [vidur-2007.github.io/sadhya-siddhi](https://vidur-2007.github.io/sadhya-siddhi/)
💻 Source code: [github.com/Vidur-2007/sadhya-siddhi](https://github.com/Vidur-2007/sadhya-siddhi)

</div>
