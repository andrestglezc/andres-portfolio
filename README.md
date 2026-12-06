# Nostalgia OS 2 🖥️

> A custom desktop OS in the browser, used as a portfolio. The wallpaper is the landing page and every case study is a window.

![Nostalgia OS 2 desktop with the README note open over the About window](docs/readme-hero.png)

**Live:** [atgc.design](https://www.atgc.design)

---

## What is this?

Version 1 was a faithful Windows 98 clone. Version 2 keeps the idea (a computer you explore) and gives it its own identity: bold editorial type, a fanned hand of case-study cards, hard-shadow windows, a dock, and a command palette.

## Features

- **Desktop as landing page**: headline, live Santiago clock and a fanned hand of 8 featured case studies, visible before any click
- **15 case studies** in the Work app, newest first, from Tab Hero to Perficient
- **Window manager**: drag, resize from edges, maximize, minimize to the dock with a genie effect, mouse, touch and keyboard
- **Dock** with running indicators, plus tiles for open case studies
- **Command palette** (`⌘K` / `Ctrl K`) to search apps, case studies and actions
- **Apps**: About, Work, case-study reader, Resume (PDF), Contact, Music, Arcade, O'Malley, README, Now, System
- **Arcade** with a playable Minesweeper, plus loops of old favourites
- **Now**: what I'm building, learning and listening to this month
- **English and Spanish**: one toggle switches the whole site; first visit follows the browser, the choice is saved
- **Recruiter mode**: a plain, printable one-page summary, one click from the top bar or palette
- **Three themes**: Teal '98 (default), Paper, and Ink (saved per visitor)
- **Screensavers**: bouncing logo, flying keycaps, starfield and pipes
- **Tecla**, a keycap mascot whose eyes follow your pointer and who nods off when you go idle
- **Boot, sleep, restart, shut down**: the boot plays once per session and is skippable
- **Visitor counter** that stores nothing about you (no IP, no cookie)
- **Phones** get the same content and look as one scrolling page
- Respects `prefers-reduced-motion`; everything is keyboard reachable

## Tech stack

| Layer      | Technology                                   |
| ---------- | -------------------------------------------- |
| Framework  | Next.js 16 (App Router)                      |
| Language   | TypeScript                                   |
| Styling    | One CSS file of design tokens (`globals.css`) |
| Animation  | Framer Motion                                |
| State      | Zustand                                      |
| Fonts      | Bricolage Grotesque, EB Garamond, Geist, Geist Mono (self-hosted by `next/font`) |
| Hosting    | Vercel                                       |
| Visits     | Upstash Redis / Vercel KV (optional)         |

## Where things live

```
src/lib/content.ts     every word on the site in English (profile, case studies, skills, experience)
src/lib/content.es.ts  the same content in Spanish
src/lib/strings.ts     interface strings in both languages
src/os/                the OS: store, app registry, windows, dock, top bar, boot, palette, recruiter mode
src/apps/              one file per app
src/mobile/            the phone layout
src/app/globals.css    tokens, themes and all component styles
src/app/api/visits/    the visitor counter
tools/resume/          HTML source for public/resume.pdf
```

To add a case study: add an entry to `caseStudies` and its key to `caseStudyOrder` in `content.ts`, then add the Spanish version in `content.es.ts`. The Work app, palette, recruiter page and phone layout pick it up. To show it in the desktop fan, add it to `featuredOrder` (8 fit).

## Run locally

```bash
npm install
npm run dev
```

The visitor counter stays hidden until you set `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` (or the `KV_REST_API_*` pair from Vercel KV). Everything else works without them.

---

## Built With AI

This project was designed and built using an AI-augmented workflow:

- **Claude (Anthropic)** — planning, architecture, content strategy
- **Claude Code** — primary development tool, built the entire OS from the ground up
- **Google Gemini** — supplementary research and ideation

Version 1 went from concept to deployed site in a single Claude Code session. Version 2 rebuilt it from scratch with the same workflow. It's exactly the kind of AI-augmented work I advocate for professionally.

---

## About

**Andrés T. González C.**  
Product UX/AI Designer  
Senior UX Technical Consultant @ Perficient · Founder @ TheMiraiLab

- 🌐 [atgc.design](https://atgc.design)
- 💼 [linkedin.com/in/andres-gonzalez-ux](https://linkedin.com/in/andres-gonzalez-ux)
- ✉️ andres.t.glez.c@gmail.com
- 📍 Santiago, Chile · Open to remote

---

_"There is something about this world, this time in tech and the internet, that I am pretty sure you miss too."_
