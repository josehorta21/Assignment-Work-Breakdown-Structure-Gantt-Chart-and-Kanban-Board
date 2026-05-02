# 3. Kanban Board

> **Snapshot date:** May 1, 2026

| 📋 Backlog | 🎯 To Do | 🚧 In Progress | 👀 Review | ✅ Done | 🛑 Blocked |
|-----------|---------|----------------|-----------|---------|-----------|
| Estimator history (DB-backed) | Auto-acknowledgment email | Cross-machine setup docs | Chatbot timeout fix | Gallery component | Await high-res photos from owner |
| Multi-language support (ES/EN) | Deployment runbook | Mobile responsive polish | Performance audit results | EmailJS contact form | |
| User accounts & login | Add basic analytics | Functional testing | | Watch value estimator | |
| Inventory module for owner | | | | Vercel + Render deployment | |
| | | | | Brand & retro design system | |
| | | | | Express API proxy | |

## Card Details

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

## Documentation

The Kanban board makes the **current state of work** legible at a glance — something the WBS and Gantt cannot do as well, because they show the *plan* rather than reality. With six columns, the board exposes three useful patterns: the **Done** column is the largest (most of the build is complete), the **In Progress** column is intentionally small (only three concurrent items, since this is a one-person project and WIP needs to stay low), and the **Blocked** column makes a real bottleneck visible — restoration content cannot progress until the owner sends high-resolution photos. Tracking that as a card rather than a hidden todo means it can be unblocked the moment the photos arrive, instead of being forgotten. The board also acts as a feed: cards move left-to-right over time, and looking at recent movement (e.g., the timeout fix moving to Review this week) gives a fast read on momentum without opening any other tool.
