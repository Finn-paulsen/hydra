# HYDRA

A fictional government archive as a retro desktop in the browser. You log in to a mainframe that takes its security far too seriously, wait for it to finish its policy checks and land on a desktop from around 2003.

![Teal retro desktop with an open inbox and a terminal window](docs/screenshot.png)

> **It is a game world.** Agencies, people, files and messages are made up. Nothing connects to a real system, and everything you do stays in your browser. The interface is in German.

## What is inside

- A login with connection errors, a lockdown after three wrong attempts and a policy check at startup
- A desktop with movable windows, a start menu, a taskbar and file search
- File explorer, document archive and an inbox full of official mail
- A terminal with its own commands; `help` lists most of them
- User administration and an event log, for administrators only

There is more behind it than the desktop shows. The terminal is a good place to start.

## Run it

You need [Node.js](https://nodejs.org) 20.19 or newer.

```bash
git clone https://github.com/Finn-paulsen/hydra.git
cd hydra
npm install
npm run dev
```

Open the address shown in the terminal and log in with `demo` / `demo`, or `admin` / `admin` for the administrator view. The login takes half a minute. That is intentional.

`npm run typecheck` checks the types, `npm run build` creates the production version.

## Built with

React 18, TypeScript and Vite. Windows are managed in [`src/components/FensterManager.tsx`](src/components/FensterManager.tsx), the login is in [`src/components/LoginModal.tsx`](src/components/LoginModal.tsx). Older notes are in [`docs/archive`](docs/archive).

## Status

An experiment that keeps changing. See [SECURITY.md](SECURITY.md) before you run it anywhere other than your own computer.

## License

Copyright (c) 2026 Finn Paulsen. All rights reserved.

Die Nutzung, Vervielfältigung, Veränderung oder Weitergabe dieses Codes ist ohne meine ausdrückliche Erlaubnis nicht gestattet.
