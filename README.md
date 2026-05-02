# Seattle Watch Repair — Project Management Artifacts

This repository documents the **Seattle Watch Repair** website project from a project management perspective. It contains three deliverables:

1. **Work Breakdown Structure (WBS)** — hierarchical decomposition of the project into phases, deliverables, and tasks.
2. **Gantt Chart** — timed schedule with dependencies, milestones, and progress.
3. **Kanban Board** — current snapshot of in-flight work, organized by status.

> All diagrams are written in [Mermaid](https://mermaid.js.org/) syntax (or Markdown tables) and render natively on GitHub.

---

## About the Project

**Seattle Watch Repair** is a production web application for a local antique watch restoration business. It combines a marketing site, a curated before/after restoration gallery, an AI-powered chatbot, and an AI watch value estimator.

| Layer | Technology |
|-------|-----------|
| Frontend | React + Vite, deployed on Vercel |
| Backend | Node.js + Express proxy, deployed on Render |
| AI Integration | Anthropic Claude API |
| Email | EmailJS |
| Source Control | GitHub |
| Design | Figma — retro 1970s/80s aesthetic |

The project has clear phases (planning, design, development, AI integration, testing, deployment, post-launch), real dependencies between tasks, and distinct workstreams — making it well-suited for demonstrating WBS, Gantt, and Kanban.

---

## Table of Contents

1. [Work Breakdown Structure](#1-work-breakdown-structure-wbs)
2. [Gantt Chart](#2-gantt-chart)
3. [Kanban Board](#3-kanban-board)

---

## 1. Work Breakdown Structure (WBS)

### Visual Tree Diagram

```mermaid
flowchart TD
    P([Seattle Watch Repair Website]):::root

    P --> P1[1. Planning & Discovery]:::phase
    P --> P2[2. Design]:::phase
    P --> P3[3. Frontend Development]:::phase
    P --> P4[4. AI Integration]:::phase
    P --> P5[5. Testing & QA]:::phase
    P --> P6[6. Deployment]:::phase
    P --> P7[7. Post-Launch]:::phase

    P1 --> P1a[1.1 Requirements]:::deliv
    P1 --> P1b[1.2 Project Setup]:::deliv
    P1a --> P1a1[Owner interview]:::task
    P1a --> P1a2[Competitor research]:::task
    P1a --> P1a3[Tech stack selection]:::task
    P1b --> P1b1[Create GitHub repo]:::task
    P1b --> P1b2[Vite + React boilerplate]:::task
    P1b --> P1b3[Configure environments]:::task

    P2 --> P2a[2.1 Brand Identity]:::deliv
    P2 --> P2b[2.2 UX/UI Wireframes]:::deliv
    P2a --> P2a1[Retro aesthetic moodboard]:::task
    P2a --> P2a2[Color palette & typography]:::task
    P2b --> P2b1[Homepage wireframe]:::task
    P2b --> P2b2[Gallery layout]:::task
    P2b --> P2b3[Estimator & chat UI]:::task
    P2b --> P2b4[Contact form layout]:::task

    P3 --> P3a[3.1 Core Layout]:::deliv
    P3 --> P3b[3.2 Gallery]:::deliv
    P3 --> P3c[3.3 Forms]:::deliv
    P3a --> P3a1[Header & navigation]:::task
    P3a --> P3a2[Hero section]:::task
    P3a --> P3a3[Footer]:::task
    P3b --> P3b1[Image enhancement Topaz/Upscayl]:::task
    P3b --> P3b2[Before/after component]:::task
    P3b --> P3b3[Handle missing pairs]:::task
    P3c --> P3c1[Contact form UI]:::task
    P3c --> P3c2[EmailJS integration]:::task

    P4 --> P4a[4.1 Express Proxy]:::deliv
    P4 --> P4b[4.2 Chatbot]:::deliv
    P4 --> P4c[4.3 Watch Estimator]:::deliv
    P4a --> P4a1[Express server setup]:::task
    P4a --> P4a2[/api/chat endpoint/]:::task
    P4a --> P4a3[/api/estimate endpoint/]:::task
    P4b --> P4b1[Chat UI component]:::task
    P4b --> P4b2[Conversation state]:::task
    P4b --> P4b3[Error & timeout handling]:::task
    P4c --> P4c1[Estimator form]:::task
    P4c --> P4c2[Anthropic prompt design]:::task
    P4c --> P4c3[Render result card]:::task

    P5 --> P5a[5.1 Functional Testing]:::deliv
    P5 --> P5b[5.2 Compatibility]:::deliv
    P5a --> P5a1[Form submission tests]:::task
    P5a --> P5a2[AI feature smoke tests]:::task
    P5b --> P5b1[Mobile responsiveness]:::task
    P5b --> P5b2[Cross-browser testing]:::task
    P5b --> P5b3[Performance audit]:::task

    P6 --> P6a[6.1 Frontend Deploy]:::deliv
    P6 --> P6b[6.2 Backend Deploy]:::deliv
    P6 --> P6c[6.3 Domain]:::deliv
    P6a --> P6a1[Vercel project setup]:::task
    P6a --> P6a2[Frontend env vars]:::task
    P6b --> P6b1[Render service setup]:::task
    P6b --> P6b2[Backend env vars + API key]:::task
    P6c --> P6c1[DNS configuration]:::task
    P6c --> P6c2[SSL verification]:::task

    P7 --> P7a[7.1 Maintenance]:::deliv
    P7 --> P7b[7.2 Iteration]:::deliv
    P7a --> P7a1[Bug fixes]:::task
    P7a --> P7a2[Content updates]:::task
    P7a --> P7a3[Cross-machine setup docs]:::task
    P7b --> P7b1[Auto-acknowledgment email]:::task
    P7b --> P7b2[Estimator history feature]:::task

    classDef root fill:#1f2937,color:#fff,stroke:#111,stroke-width:2px
    classDef phase fill:#3b82f6,color:#fff,stroke:#1e40af
    classDef deliv fill:#fbbf24,color:#000,stroke:#b45309
    classDef task fill:#e5e7eb,color:#000,stroke:#6b7280
```

### Hierarchical Outline

> **Legend:** **Level 1 = Phase**, **Level 2 = Deliverable**, **Level 3 = Task**

**1. Planning & Discovery**
- 1.1 Requirements
  - 1.1.1 Owner interview
  - 1.1.2 Competitor research
  - 1.1.3 Tech stack selection
- 1.2 Project Setup
  - 1.2.1 Create GitHub repository
  - 1.2.2 Initialize Vite + React boilerplate
  - 1.2.3 Configure local and production environments

**2. Design**
- 2.1 Brand Identity
  - 2.1.1 Retro 1970s/80s moodboard
  - 2.1.2 Color palette and typography
- 2.2 UX/UI Wireframes
  - 2.2.1 Homepage wireframe
  - 2.2.2 Gallery layout
  - 2.2.3 Estimator and chatbot UI
  - 2.2.4 Contact form layout

**3. Frontend Development**
- 3.1 Core Layout
  - 3.1.1 Header and navigation
  - 3.1.2 Hero section
  - 3.1.3 Footer
- 3.2 Gallery
  - 3.2.1 Image enhancement (Topaz / Upscayl / Real-ESRGAN)
  - 3.2.2 Before/after component
  - 3.2.3 Graceful handling of incomplete photo pairs
- 3.3 Forms
  - 3.3.1 Contact form UI
  - 3.3.2 EmailJS integration

**4. AI Integration**
- 4.1 Express Proxy
  - 4.1.1 Express server setup
  - 4.1.2 `/api/chat` endpoint
  - 4.1.3 `/api/estimate` endpoint
- 4.2 Chatbot
  - 4.2.1 Chat UI component
  - 4.2.2 Conversation state management
  - 4.2.3 Error and timeout handling
- 4.3 Watch Value Estimator
  - 4.3.1 Estimator form
  - 4.3.2 Anthropic prompt design
  - 4.3.3 Result card rendering

**5. Testing & QA**
- 5.1 Functional Testing
  - 5.1.1 Form submission tests
  - 5.1.2 AI feature smoke tests
- 5.2 Compatibility
  - 5.2.1 Mobile responsiveness
  - 5.2.2 Cross-browser testing
  - 5.2.3 Performance audit (Lighthouse)

**6. Deployment**
- 6.1 Frontend Deployment
  - 6.1.1 Vercel project setup
  - 6.1.2 Frontend environment variables
- 6.2 Backend Deployment
  - 6.2.1 Render service setup
  - 6.2.2 Backend environment variables and API key handling
- 6.3 Domain
  - 6.3.1 DNS configuration
  - 6.3.2 SSL verification

**7. Post-Launch**
- 7.1 Maintenance
  - 7.1.1 Bug fixes
  - 7.1.2 Content updates (services, biographies, payment options)
  - 7.1.3 Cross-machine setup documentation
- 7.2 Iteration
  - 7.2.1 Auto-acknowledgment email feature
  - 7.2.2 Estimator history feature

### Documentation

The WBS groups tasks by **functional phase** rather than by team role, because this project is built primarily by a single developer who plays all roles. Each Level 1 phase represents a coherent block of work where the developer's mindset shifts: planning is research, design is visual, development is engineering, AI integration is prompt-and-architecture work, testing is verification, deployment is ops, and post-launch is iteration. Splitting the work this way makes it obvious when one phase is finished enough to start the next, even though phases overlap in practice.

Key milestones are the boundaries between phases: **Planning Complete** (decisions locked in), **Design Approved** (no more layout changes mid-development), **AI Features Integrated** (the system is feature-complete), and **Production Launch**. Two assumptions worth flagging: image enhancement using Topaz/Upscayl is grouped under the Gallery deliverable rather than as its own phase because it is a recurring sub-task whenever new photos arrive from the owner; and post-launch iteration tasks (7.2) are written at a high level because the exact roadmap depends on user feedback after launch.

---

## 2. Gantt Chart

```mermaid
gantt
    title Seattle Watch Repair — Project Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    excludes weekends

    section 1 · Planning
    Owner interview & requirements    :done,    p1, 2026-02-02, 4d
    Competitor research               :done,    p2, 2026-02-04, 3d
    Tech stack selection              :done,    p3, after p1, 2d
    Repo & boilerplate setup          :done,    p4, after p3, 2d
    Planning complete                 :milestone, mPlan, after p4, 0d

    section 2 · Design
    Retro moodboard                   :done,    d1, after mPlan, 4d
    Color palette & typography        :done,    d2, after d1, 2d
    Wireframes                        :done,    d3, after d1, 5d
    Design approved                   :milestone, mDesign, after d3, 0d

    section 3 · Frontend
    Layout (header, hero, footer)     :done,    f1, after mDesign, 4d
    Gallery component                 :done,    f2, after f1, 5d
    Image enhancement workflow        :done,    f3, 2026-03-09, 4d
    Contact form + EmailJS            :done,    f4, after f2, 3d

    section 4 · AI Integration
    Express proxy & API key handling  :done,    ai1, 2026-03-16, 3d
    Chat endpoint + UI                :done,    ai2, after ai1, 5d
    Estimator endpoint                :done,    ai3, after ai2, 4d
    Estimator UI                      :done,    ai4, after ai3, 3d
    AI features integrated            :milestone, mAI, after ai4, 0d

    section 5 · Testing & QA
    Functional testing                :active,  t1, after mAI, 4d
    Mobile responsiveness             :        t2, after t1, 3d
    Cross-browser testing             :        t3, after t1, 3d
    Performance audit                 :        t4, after t2, 2d

    section 6 · Deployment
    Vercel deploy (frontend)          :        dep1, after t4, 1d
    Render deploy (backend)           :        dep2, after t4, 1d
    DNS & domain config               :        dep3, after dep1, 2d
    Production launch                 :milestone, mLaunch, after dep3, 0d

    section 7 · Post-Launch
    Bug fixes & polish                :        pl1, after mLaunch, 5d
    Content updates                   :        pl2, after mLaunch, 4d
    Cross-machine setup docs          :        pl3, after mLaunch, 3d
```

> **Legend:** ✅ filled bars = `done` · 🟦 striped bar = currently `active` · ⏳ open bars = scheduled · ◆ diamonds = milestones

### Documentation

The schedule runs from early February through mid-May 2026, structured around four major milestones: **Planning Complete**, **Design Approved**, **AI Features Integrated**, and **Production Launch**. Most dependencies are sequential — frontend cannot start until design is approved, AI integration cannot start until the frontend forms exist to host it, and deployment cannot start until testing is complete. A few tasks run in parallel: competitor research and the owner interview overlap in the planning phase, the wireframes overlap with color palette work, and mobile responsiveness can run alongside cross-browser testing during QA.

The biggest constraint is that this is a single-developer project, so two tasks scheduled in parallel still consume the same person's time. I prioritized work that **unblocks downstream phases** — for example, completing the Express proxy and API key handling first in the AI phase, because both the chatbot and the estimator depend on it. The critical path runs through Planning → Design → Frontend (Layout → Gallery → Forms) → AI (Proxy → Endpoints → UIs) → Testing → Deployment, and any slip in those tasks delays the launch milestone directly. As of the current snapshot, planning, design, frontend, and AI integration are complete, and **functional testing is in progress** — putting the project on track for the May launch milestone.

---

## 3. Kanban Board

> **Snapshot date:** May 1, 2026

| 📋 Backlog | 🎯 To Do | 🚧 In Progress | 👀 Review | ✅ Done | 🛑 Blocked |
|-----------|---------|----------------|-----------|---------|-----------|
| Estimator history (DB-backed) | Auto-acknowledgment email | Cross-machine setup docs | Chatbot timeout fix | Gallery component | Await high-res photos from owner |
| Multi-language support (ES/EN) | Deployment runbook | Mobile responsive polish | Performance audit results | EmailJS contact form | |
| User accounts & login | Add basic analytics | Functional testing | | Watch value estimator | |
| Inventory module for owner | | | | Vercel + Render deployment | |
| | | | | Brand & retro design system | |
| | | | | Express API proxy | |

### Card Details

| Card | Status | Description |
|------|--------|-------------|
| Estimator history | Backlog | Persist past estimates per user. Requires database — out of MVP scope. |
| Multi-language support | Backlog | Spanish/English toggle. Useful for Veracruz-side contacts. |
| User accounts & login | Backlog | Required if we add history or saved jobs. Defer until demand exists. |
| Inventory module | Backlog | Owner-facing dashboard to track watches received and shipped. |
| Auto-acknowledgment email | To Do | Send the customer an instant confirmation when they submit the contact form. Identified from swimlane analysis. |
| Deployment runbook | To Do | Document Vercel + Render deploy order and verification steps. Prevents the "frontend deployed before backend" bug. |
| Add basic analytics | To Do | Plausible or GA4 to track form conversion. |
| Cross-machine setup docs | In Progress | README and `.env.example` so the project runs cleanly on a fresh machine. Active focus this week. |
| Mobile responsive polish | In Progress | Tightening breakpoints on the gallery and estimator on small screens. |
| Functional testing | In Progress | Manual smoke tests across all forms and AI endpoints before launch. |
| Chatbot timeout fix | Review | Refactor merged the network-error and timeout paths into one error component. Ready for QA verification. |
| Performance audit results | Review | Lighthouse run is done — needs review to decide what to optimize. |
| Gallery component | Done | Before/after pairs with graceful handling of missing photos. |
| EmailJS contact form | Done | Client-side delivery to owner's inbox. |
| Watch value estimator | Done | Form + Anthropic-backed valuation rendered as a result card. |
| Vercel + Render deployment | Done | Both environments live with secrets configured. |
| Brand & retro design system | Done | Approved color palette, typography, and component aesthetic. |
| Express API proxy | Done | Hides the Anthropic key from the client. |
| Await high-res photos from owner | Blocked | Cannot finish two restoration entries until the owner sends original-quality images. Pinged again on Apr 28. |

### Documentation

The Kanban board makes the **current state of work** legible at a glance — something the WBS and Gantt cannot do as well, because they show the *plan* rather than reality. With six columns, the board exposes three useful patterns: the **Done** column is the largest (most of the build is complete), the **In Progress** column is intentionally small (only three concurrent items, since this is a one-person project and WIP needs to stay low), and the **Blocked** column makes a real bottleneck visible — restoration content cannot progress until the owner sends high-resolution photos. Tracking that as a card rather than a hidden todo means it can be unblocked the moment the photos arrive, instead of being forgotten. The board also acts as a feed: cards move left-to-right over time, and looking at recent movement (e.g., the timeout fix moving to Review this week) gives a fast read on momentum without opening any other tool.

---

## Repository Structure

```
seattle-watch-repair-pm/
├── README.md                  # This file (all three artifacts + descriptions)
├── docs/                      # Individual files (same content, isolated)
│   ├── 01-wbs.md
│   ├── 02-gantt-chart.md
│   └── 03-kanban-board.md
└── video-script.md            # Outline for the YouTube presentation
```

## Related Work

The flow chart documentation for this same project is at:
[Assignment-Creating-and-Presenting-Multiple-Flow-Charts](https://github.com/josehorta21/Assignment-Creating-and-Presenting-Multiple-Flow-Charts)

## Video Presentation

🎥 **YouTube link:** _add link here after upload_

See [`video-script.md`](./video-script.md) for the speaking outline used in the recording.

## Author

Horta — Computer Science, North Seattle College
