# 2. Gantt Chart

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

## Documentation

The schedule runs from early February through mid-May 2026, structured around four major milestones: **Planning Complete**, **Design Approved**, **AI Features Integrated**, and **Production Launch**. Most dependencies are sequential — frontend cannot start until design is approved, AI integration cannot start until the frontend forms exist to host it, and deployment cannot start until testing is complete. A few tasks run in parallel: competitor research and the owner interview overlap in the planning phase, the wireframes overlap with color palette work, and mobile responsiveness can run alongside cross-browser testing during QA.

The biggest constraint is that this is a single-developer project, so two tasks scheduled in parallel still consume the same person's time. I prioritized work that **unblocks downstream phases** — for example, completing the Express proxy and API key handling first in the AI phase, because both the chatbot and the estimator depend on it. The critical path runs through Planning → Design → Frontend (Layout → Gallery → Forms) → AI (Proxy → Endpoints → UIs) → Testing → Deployment, and any slip in those tasks delays the launch milestone directly. As of the current snapshot, planning, design, frontend, and AI integration are complete, and **functional testing is in progress** — putting the project on track for the May launch milestone.
