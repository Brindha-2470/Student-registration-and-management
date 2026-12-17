# StudentHub React Student Registration & Management

This React/Vite project implements the Stitch-exported StudentHub screens as reusable React components while retaining the supplied design-system palette, typography, cards, sidebar, table, form, and responsive layout. The original HTML screen exports are preserved in `public/*_stitch_reference.html` for comparison.

## Features
- Dashboard summary and department enrollment view
- Student registration with required-field, email, phone, date, department, year, and Student ID validation
- Student list with live text search and department filtering
- View student profile
- Edit student details
- Delete with confirmation
- Duplicate Student ID and email checks
- Browser `localStorage` persistence
- Responsive desktop, tablet, and mobile layout

> This is a front-end demo with browser-local persistence. A shared database, login, server-side validation, and production image upload require a backend.

## Run in VS Code
1. Install Node.js LTS (npm is included).
2. Extract this project ZIP and open the `StudentHub_React` folder in VS Code.
3. Open **Terminal → New Terminal**.
4. Run:
   ```bash
   npm install
   npm run dev
   ```
5. Open the local URL printed by Vite (usually `http://localhost:5173`).
6. To verify a production build:
   ```bash
   npm run build
   ```
7. Optional production preview:
   ```bash
   npm run preview
   ```

Student records are saved in the current browser's localStorage. Use the browser's site data controls to clear demo data.


### Windows Rollup compatibility
This project includes an npm override to use `@rollup/wasm-node` through Vite, which can avoid loading the blocked native Rollup Windows binary on systems with restrictive Application Control policies. Run `npm install` after extracting before `npm run dev`.
