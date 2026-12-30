# Basic React Counter App

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/Basic_React_Counter_App)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


A small React app for practising state with the `useState` hook. Two buttons move a counter up and down, and it stays between **0 and 20**.

## Features

- **Count Up** adds 1 to the counter, up to a maximum of 20.
- **Count Down** subtracts 1, down to a minimum of 0.
- An alert pops up if you try to go past either limit.

## Tech stack

- React 18
- Vite 5
- ESLint

## Getting started

```bash
git clone https://github.com/tirthchoksi72/Basic_React_Counter_App.git
cd Basic_React_Counter_App
npm install
npm run dev
```

Then open the local URL Vite prints, usually http://localhost:5173.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## What I learned

- Managing component state with `useState`
- Handling click events in React
- Adding simple guard conditions to UI logic
