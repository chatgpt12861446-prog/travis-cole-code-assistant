# Travis Cole — Code Assistant

A premium, simulated AI chatbot UI showcase. 100% client-side (no real AI, no backend, no API keys). Built with Next.js 16 + a single-file HTML demo (public/chatbot.html).

---

## Deploy to Vercel (via GitHub) — Step by Step

### 1. Unzip this folder
Unzip travis-cole-code-assistant.zip somewhere on your computer. You'll get a folder called travis-cole-code-assistant.

### 2. Create a GitHub repository
1. Go to https://github.com and sign in (create a free account if needed).
2. Click the + icon (top-right) -> New repository.
3. Name it travis-cole-code-assistant.
4. Choose Public or Private (either works).
5. Don't add a README or .gitignore (this folder already has one).
6. Click Create repository.

### 3. Push the files to GitHub
Open a terminal INSIDE the unzipped travis-cole-code-assistant folder, then run:

  git init
  git add .
  git commit -m "Initial commit - Travis Cole Code Assistant"
  git branch -M main
  git remote add origin https://github.com/YOUR_USERNAME/travis-cole-code-assistant.git
  git push -u origin main

Replace YOUR_USERNAME with your actual GitHub username.

Don't have git? Install it from https://git-scm.com

### 4. Deploy on Vercel
1. Go to https://vercel.com and sign up / log in.
2. Click Continue with GitHub (authorize Vercel when asked).
3. Click Add New... -> Project.
4. Find your travis-cole-code-assistant repo -> click Import.
5. Vercel auto-detects Next.js - don't change any settings.
6. Click Deploy.

Wait ~1-2 minutes. Vercel gives you a live URL like:
https://travis-cole-code-assistant.vercel.app

### 5. Future updates
Every time you git push to main, Vercel auto-redeploys.

---

## Local development (optional)

  npm install
  npm run dev

Open http://localhost:3000

---

## What's inside

- public/chatbot.html  -> The actual chatbot tool (single-file, self-contained)
- public/profile.png   -> Sidebar profile picture
- src/app/page.tsx     -> The / route, embeds chatbot.html in a full-screen iframe
- package.json         -> Dependencies + scripts (Next.js 16, React, Prisma, Tailwind, shadcn/ui)

No environment variables or API keys are required - the chatbot is fully simulated in the browser.
