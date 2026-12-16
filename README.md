<p align="center">
  <img src="screenshots/icon.png" width="96" alt="Dhrava app icon" />
</p>

<h1 align="center">Dhrava</h1>
<p align="center"><b>Discipline made gentle.</b> A daily health companion for people on GLP-1 and other medicines.</p>

<p align="center">
  <a href="https://thezord.github.io/dhrava/"><b>▶ Try the live demo</b></a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#how-its-built">How it's built</a>
</p>

<p align="center">
  <img alt="Expo SDK 58" src="https://img.shields.io/badge/Expo-SDK%2058-000020?logo=expo" />
  <img alt="React Native" src="https://img.shields.io/badge/React%20Native-0.88-61DAFB?logo=react&logoColor=black" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white" />
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3ECF8E?logo=supabase&logoColor=white" />
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-iOS%20%7C%20Android%20%7C%20Web-0F5F73" />
</p>

---

## The problem

Millions of people are starting GLP-1 medicines (semaglutide, tirzepatide) to manage diabetes and weight,
often alongside tablets, insulin and new routines: fasting, protein targets, exercise. Today they juggle
a pill reminder app, a fasting timer, a fitness app and screenshots of lab reports, and still arrive at
the doctor with no clear picture of how the last few weeks went.

**Dhrava puts the whole routine in one calm app**, built first for India: medicines and GLP-1 dose
steps, intermittent fasting, meals and protein, workouts and gym visits, mood and breathing, lab
results, and one-tap reports for the doctor or trainer.

> **Live demo:** [thezord.github.io/dhrava](https://thezord.github.io/dhrava/) runs the real app in your
> browser with a fictional user's four weeks of sample data. No sign-up; anything you change stays in
> your browser. Best viewed at phone width (or open it on your phone).

## Screenshots

<p id="screenshots" align="center">
  <img src="screenshots/home.jpg" width="200" alt="Home: live fasting ring and today's medicines" />
  <img src="screenshots/meds.jpg" width="200" alt="Medicines: GLP-1 dose step chart" />
  <img src="screenshots/workout.jpg" width="200" alt="Workout: weekly minutes and quick-start workouts" />
  <img src="screenshots/mind.jpg" width="200" alt="Mind: mood check-in and guided breathing" />
</p>
<p align="center">
  <img src="screenshots/progress.jpg" width="200" alt="Progress: adherence, weight change and dose history" />
  <img src="screenshots/health-records.jpg" width="200" alt="Health records: lab results with plain-language advice" />
  <img src="screenshots/report.jpg" width="200" alt="Doctor report builder" />
  <img src="screenshots/ai-profile.jpg" width="200" alt="AI health profile built from the user's own logs" />
</p>

## Highlights

- **Medicines that fit real routines.** Weekly GLP-1 shots with injection-site tracking and a dose-step chart,
  daily tablets and insulin, reminders, and one-tap "Take all" for the morning or night bundle.
- **Fasting that explains itself.** A live ring with phases (fat burning, ketosis, autophagy), eating-window
  countdown and history.
- **Lab results that make sense.** Upload a photo or PDF of a lab report or prescription; a Supabase Edge
  Function sends it to Claude to read the values, which are checked against a catalogue of nearly 40 common tests
  and turned into trends and plain-language next steps. Prescriptions become
  medicine schedules automatically.
- **Reports in one tap.** Doctor and trainer summaries as A4 PDFs with inline SVG charts, shareable over WhatsApp.
- **Family and gym.** Family members can follow a summary the user chooses to share; a QR gym pass links
  to the companion gym app (`partner/`).
- **iPhone-native touches.** Real Liquid Glass on iOS 26, dark mode, and Home/Lock Screen widgets for the
  next dose and the fasting timer.
- **Privacy first.** Works fully offline; cloud backup is opt-in, and every table is locked down with
  Postgres Row Level Security so each person can only ever read their own rows.

## How it's built

| Layer | Choice |
| --- | --- |
| App | React Native 0.88 + **Expo SDK 58**, Expo Router (file-based routes), TypeScript, React Compiler |
| UI | Custom design system (teal + coral, glass cards), `expo-glass-effect`, `react-native-svg` charts, Reanimated |
| Data | Local-first store on AsyncStorage, debounced backup of the whole data set to Supabase |
| Backend | **Supabase**: email one-time-code sign-in, Postgres with Row Level Security, Edge Functions (Deno) |
| AI | Claude via an Edge Function for reading lab reports and prescriptions (the API key lives only on the server) |
| Native | Notifications, iOS widgets (`expo-widgets`), PDF export (`expo-print`), sharing, audio |
| Web | Same codebase exported with `expo export -p web` and served from GitHub Pages |

About 11,000 lines of TypeScript across 24 screens. The source code is in a private repository; this page shows the product and a live demo.

## Status

Early-stage startup project, built December 2026. Being tested on iPhone ahead of a first test
release in India. Apple Health / Health Connect sync and SMS sign-in are next.

## About this repository

This is the public showcase for Dhrava: screenshots and the live web demo (a compiled build in `docs/`,
served by GitHub Pages). The app's source code is kept private while the product is in development.

Built by [Aneesh](https://github.com/THEZORD).
