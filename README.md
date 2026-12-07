<p align="center">
  <img src=".github/assets/banner.svg" alt="Schola: practice built from your own courses" width="100%">
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-0A140F?style=flat-square&logo=nextdotjs&logoColor=F0EBE0">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-0D5F3B?style=flat-square&logo=typescript&logoColor=F0EBE0">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Prisma-0D5F3B?style=flat-square&logo=postgresql&logoColor=F0EBE0">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind-shadcn%2Fui-0D5F3B?style=flat-square&logo=tailwindcss&logoColor=F0EBE0">
  <img alt="Course" src="https://img.shields.io/badge/CSC%203324-Al%20Akhawayn%20University-BD7B3B?style=flat-square">
</p>

<p align="center">
  <a href="#what-is-schola">What is Schola</a> ·
  <a href="#why-it-matters">Why it matters</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#trust-by-design">Trust by design</a> ·
  <a href="#getting-started">Getting started</a>
</p>

---

## What is Schola

**Schola is an AI-powered learning platform that turns a professor's own course materials into adaptive practice for students, and shows the professor which concepts the class is struggling with.**

Most study tools work from generic content. Schola works from *your* course: the slides, readings and notes the instructor already teaches from. Students practise on questions drawn from that material, at the level they need. Instructors get a clear, concept-by-concept picture of where the class stands, in time to fix it in the next lecture rather than after the exam.

<p align="center">
  <img src=".github/assets/schola-landing.webp" alt="Schola landing page in the Cedar Hall dark theme" width="92%">
</p>

## Why it matters

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎓 For students</h3>
      <ul>
        <li><b>Practice that matches the course.</b> Every question comes from the material your professor actually taught, with the file and slide it came from.</li>
        <li><b>Practice that adapts.</b> Schola finds the concepts you are weakest on and steers practice there, instead of drilling what you already know.</li>
        <li><b>Help without shortcuts.</b> Hints guide you to the answer; on graded work the AI never writes it for you.</li>
        <li><b>One place for your progress.</b> Deadlines, released grades, instructor feedback and your practice log, side by side.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🧑‍🏫 For instructors</h3>
      <ul>
        <li><b>Questions without the busywork.</b> Upload materials once; Schola drafts questions and you approve, edit or reject them.</li>
        <li><b>See the class, concept by concept.</b> Class insights show which topics most students miss, so the next lecture can address them.</li>
        <li><b>Grade faster, stay in control.</b> AI drafts grades against your own criteria; nothing reaches a student until you approve and release it.</li>
        <li><b>Spot who needs help.</b> Individual student profiles show progress and weak concepts early.</li>
      </ul>
    </td>
  </tr>
</table>

## How it works

<p align="center">
  <img src=".github/assets/how-it-works.svg" alt="1. Upload materials, 2. Review AI questions, 3. Students practise adaptively, 4. See what to reteach" width="100%">
</p>

## Trust by design

Schola is built around rules the system enforces, not just promises:

| | Rule |
|---|---|
| ✍️ | **The AI never writes a student's graded work.** On graded tasks it gives instructor-approved hints only. |
| ✅ | **AI grades are drafts.** Nothing reaches a student until an instructor approves and releases it. |
| 📎 | **Every generated question and piece of feedback cites its source** file and page or slide. |
| 🔒 | **Students see only their own data; instructors see only their own courses.** |
| 👥 | **Class-wide statistics are hidden for groups of fewer than 5 students**, so no one can be singled out. |

## Features at a glance

| Students | Instructors |
|---|---|
| Home with deadlines, recent grades and updates | Home with the question review queue first |
| Course overview and study plan | Course setup and material uploads |
| Understanding checks and assessment breakdown | Question review queue |
| Adaptive practice with hints | Class insights and individual student profiles |
| Progress and practice log | Assignment setup and AI grading criteria chat |
| Assignments, submissions and released feedback | Submission grading, grade release and feedback review |
| | Resource coverage and course chat |

Two visual themes, **Cedar Hall** (forest green) and **Winter Quad** (terracotta), each in light and dark mode, with a campus backdrop and full reduced-motion support.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js (App Router), front-end and back-end in one app |
| Language | TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| Database | PostgreSQL via Prisma |
| Sign-in and roles | Auth.js (student, instructor) |
| AI | Server-side only; simulated by default (`AI_MODE="mock"`) |
| 3D | three.js / React Three Fiber (landing and sign-in scene) |

## Getting started

**Requirements:** Node.js 20+, PostgreSQL running locally.

```bash
# 1. Install dependencies (also generates the Prisma client)
npm install

# 2. Configure the environment
cp .env.example .env        # then set DATABASE_URL and AUTH_SECRET

# 3. Create the database schema and load demo data
npm run db:migrate
npm run db:seed

# 4. Start the app
npm run dev                 # http://localhost:3000
```

**Signing in:** enter a seeded university email (for example the instructor `leila.benali@schola.test`). In v1 the sign-in link is printed in the terminal instead of being emailed.

**AI:** leave `AI_MODE="mock"` to run everything with simulated AI, no key needed. See `.env.example` for the other options.

### Useful scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm test` | Run the unit tests |
| `npm run test:db` | Run the database tests |
| `npm run typecheck` | Type-check the project |
| `npm run lint` | Lint the code |
| `npm run db:studio` | Browse the database in Prisma Studio |

---

<p align="center">
  <sub>Built for <b>CSC 3324 Software Engineering</b> at <b>Al Akhawayn University</b>, Ifrane.</sub>
</p>
