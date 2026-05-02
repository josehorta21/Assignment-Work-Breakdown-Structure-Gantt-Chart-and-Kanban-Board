# 1. Work Breakdown Structure (WBS)

## Visual Tree Diagram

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

## Hierarchical Outline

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

## Documentation

The WBS groups tasks by **functional phase** rather than by team role, because this project is built primarily by a single developer who plays all roles. Each Level 1 phase represents a coherent block of work where the developer's mindset shifts: planning is research, design is visual, development is engineering, AI integration is prompt-and-architecture work, testing is verification, deployment is ops, and post-launch is iteration. Splitting the work this way makes it obvious when one phase is finished enough to start the next, even though phases overlap in practice.

Key milestones are the boundaries between phases: **Planning Complete** (decisions locked in), **Design Approved** (no more layout changes mid-development), **AI Features Integrated** (the system is feature-complete), and **Production Launch**. Two assumptions worth flagging: image enhancement using Topaz/Upscayl is grouped under the Gallery deliverable rather than as its own phase because it is a recurring sub-task whenever new photos arrive from the owner; and post-launch iteration tasks (7.2) are written at a high level because the exact roadmap depends on user feedback after launch.
