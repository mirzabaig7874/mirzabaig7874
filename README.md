Because my core repositories are private, this README serves as a showroom of my personal side projects. These projects were built using modern Vibe Coding platforms and Agentic Automation tools to explore rapid prototyping, system orchestration, and AI-driven productivity.

---

# 🤖 Agentic Workflows

A collection of AI-powered automation workflows built on [Gumloop](https://gumloop.com) or similar platform. Each workflow automates a real-world task using a combination of AI agents, web search, Gmail, and Google Sheets.

## 📁 Projects

| Project | Description | Key Tech |
|---|---|---|
| [🤖 DadBot](./dadbot/) | Weekly AI digest emailed to my daughter — science, inspiration, jokes & good news | Parallel agents, web search, HTML email |
| [📧 Inbox Cleaner](./inbox-cleaner/) | Reads 50 Gmail messages, AI-classifies junk vs. legitimate, bulk-trashes spam & logs it | Gmail, AI router, Google Sheets |
| [🗑️ Junk Mail Report](./junk-mail-report/) | Scheduled digest that reads the junk log, emails an HTML report, then clears the sheet | Google Sheets, AI formatter, Gmail |

### 🔗 How Inbox Cleaner & Junk Mail Report Work Together

```
Inbox Cleaner (on-demand)
  └── Classifies emails → logs junk to Google Sheet
        ↓
Junk Mail Report (every 5 hours)
  └── Reads sheet → sends HTML report email → clears sheet
```

These two workflows form a connected system — one writes, the other reads, reports, and resets.

## 🛠️ Tech Stack

- **Platform:** [Gumloop](https://gumloop.com)
- **AI:** Large language models via Gumloop's AI nodes
- **Integrations:** Gmail API · Google Sheets API · Web Search
- **Triggers:** Scheduled (weekly / every 5 hours) · Manual

---

# Combined Cycle Power Plant — Electrical Output Prediction

A regression ML project predicting net hourly electrical output (PE) for a Combined Cycle Power Plant, approached with a Technical Product Manager framing: business problem first, model second.
The project was done as a training project for Duke University's AI Product Management Specialization certification program.

## Project Summary

- **Problem type:** Supervised regression (continuous target: PE, in MW)
- **Features:** Ambient Temperature (AT), Exhaust Vacuum (V), Ambient Pressure (AP), Relative Humidity (RH)
- **Models compared:** Linear Regression (baseline) vs. Random Forest, via 5-fold cross-validation
- **Final model:** Tuned Random Forest
- **Final test set performance:** MAE 2.42 MW · RMSE 3.45 MW · R² 0.96
- **Key finding:** Ambient Temperature accounts for ~90% of feature importance, consistent with the physical relationship between air density and gas turbine combustion efficiency

---

# Portfolio Site — Mirza A. Baig

A clean, content-driven personal portfolio for **Mirza A. Baig**, a Technical Product Manager specializing in API-driven data platforms, microservices, and scalable product delivery across Retail, E-Commerce, and Banking.

**Live site:** [https://mirzabaig.lovable.app](https://mirzabaig.lovable.app)

## Overview

This is a single-page portfolio built as a modern React application. It showcases professional experience, skills, education, certifications, selected writings, personal projects, and LinkedIn testimonials. The design uses a warm cream-and-terracotta palette with serif display typography, subtle background graphics, and a responsive layout that works well on desktop and mobile.

The site is intentionally **content-driven**: nearly all text, images, and links live in one TypeScript file (`src/content/portfolio.ts`), so updates do not require touching JSX or component logic.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | [TanStack Start](https://tanstack.com/start) (full-stack React framework with file-based routing) |
| UI Library | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS v4 with custom theme tokens |
| Components | Radix UI primitives + custom portfolio components |
| State / Data | TanStack Query |
| Build Tool | Vite 7 |
| Package Manager | Bun |
| Hosting | Lovable Cloud / [mirzabaig.lovable.app](https://mirzabaig.lovable.app) |
