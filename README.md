# Collab AI Task Manager

A responsive team collaboration dashboard built with React, TypeScript, Vite, Tailwind CSS, Firebase, and Google Gemini support.

## Project overview

This repository contains a collaborative task and team management app with:

- Firebase authentication and Firestore backend
- Google sign-in, user profiles, and team membership management
- Task board with Kanban-style columns, progress tracking, subtasks, and task comments
- Real-time team chat and messaging
- Team creation, join codes, and role-based permissions
- PWA support for installable app experiences
- Gemini API integration for AI features via environment variables

## Tech stack

- React 19
- TypeScript
- Vite
- Tailwind CSS
- Firebase Auth + Firestore
- Google Gemini API support
- PWA support with `vite-plugin-pwa`

## Prerequisites

- Node.js 18 or newer
- npm 10 or newer
- A Firebase project with Firestore enabled
- A Gemini API key (if AI features are required)

## Local setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a local environment file called `.env.local` in the repository root and add your Gemini API key:

   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

3. Ensure your Firebase configuration is available in `firebase-applet-config.json`.
   This file is used by `src/firebase.ts` to initialize Firebase.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the app in your browser at the address shown by Vite (typically `http://localhost:3000`).

## Build and preview

- Build for production:

  ```bash
  npm run build
  ```

- Preview the production build locally:

  ```bash
  npm run preview
  ```

## Notes

- The app uses a Firebase Firestore database and expects project configuration in `firebase-applet-config.json`.
- `src/firebase.ts` initializes Firebase Auth and Firestore using that config.
- The Gemini API key is injected into the build via Vite environment variables.

## Git push commands

If this repository is not yet a Git repository, initialize it first:

```bash
cd c:\Users\sujak\Downloads\collab-ai-main\collab-ai-main
git init
git add .
git commit -m "Initial commit"
```

If you already have a remote repository configured, push your changes like this:

```bash
git add README.md
git commit -m "Update README"
# Replace main with your default branch name if needed
git push origin main
```

If you need to add a remote before pushing:

```bash
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Recommended next step

Verify your current branch with:

```bash
git branch --show-current
```

Then use that branch name in place of `main` if your repo uses `master` or another default branch.
