# AGENTS.md — Avtomaktab (YHQ o'quv va imtihon platformasi)

Shared instructions for AI coding agents working in `miuceo/avtomaktab-platform`. Read `DECISIONS.md`, `README.md`, and `YORIQNOMA.md` before changing exam, auth, or database logic.

## Project Purpose & Tech Stack

Offline-first driving school (avtomaktab) learning & GAI/YHXBB exam platform built to run on a Windows LAN (10+ classroom PCs) or Vercel + Turso cloud.
- **Stack:** Next.js (App Router), TypeScript, Tailwind CSS, Drizzle ORM + `@libsql/client` (local `./data/app.db` SQLite or remote Turso `libsql://`), Vitest (`vitest.config.ts`), Windows helper `.bat` scripts (`1-ishga-tushirish.bat`, `yangilash.bat`, `zaxira-nusxa.bat`, `yorliq-yaratish.bat`).

## Architecture & Key Paths

- `src/db/` — Drizzle schema & idempotent programmatic migration (`npm run setup` -> `src/db/migrate.ts`).
- `src/lib/exam-logic.ts` & `src/lib/test-logic.ts` — Pure unit-tested server-authoritative exam & live-test engines.
- `src/lib/setup.ts` — Race-safe first-admin setup (`/setup` locks permanently once an admin exists).
- `src/lib/i18n.ts` — Bilingual UZ/RU (`localizedText`) + translation review flags (`ru_reviewed`).
- `docs/` — Import format, specs, and `BRIEF.md`, `BRIEF-2.md`, `REVIEW-1.md`, `REVIEW-2.md`.

## Project Rules & Conventions

1. **Offline-first LAN:** Zero external CDN/font dependencies (`globals.css` uses system fonts); SVG signs/diagrams live locally in `public/seed/`.
2. **Server-authoritative exams & tests:** Never expose `is_correct` or explanations to the client during an active exam (`sanitizeQuestionForClientExam`). Fail exam on 3rd mistake (`wrong > 2`). Live tests enforce server `ends_at` deadline.
3. **CRLF for `.bat` files:** Keep `.gitattributes` CRLF rule intact for Windows `.bat` scripts.
4. **Never commit:** `.env*`, `/data/*.db*`, `node_modules/`, `.next/`, `agy-*.log`.

## Current Status & Where It Left Off (2026-12-06)

- **Branch:** `master` (`d28ba7e`, `2026-11-12` — teacher dashboard with stats & active tests, grouped dropdown menus, auto-generated student logins, beginner `.bat` launcher & `YORIQNOMA.md`).
- **How to run locally:** `npm install`, `npm run setup`, `npm run build`, `npm start` (or double-click `1-ishga-tushirish.bat` on Windows). Run tests with `npx vitest run`.
