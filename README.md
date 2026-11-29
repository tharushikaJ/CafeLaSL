# Caféla — Hikkaduwa
A bespoke React + Vite restaurant frontend. All photography comes from the supplied client images; no stock imagery or remote image dependencies.

## Start in VS Code
1. Install Node.js 20+ (22 recommended).
2. Extract the ZIP and open the `cafela` folder in VS Code.
3. Open the terminal and run `npm install` then `npm run dev`.
4. Open the URL printed by Vite (usually http://localhost:5173).

Production: `npm run build` creates `dist`; `npm run preview` serves it locally.

## Edit content
- `src/menu.txt`: all 162 priced menu entries, grouped using `@Type|Category|Page metadata`. Items use `Name|Price|Description|Tasting notes`; `!` begins a category note. Prices are in LKR. Supplied menu-page source files are kept outside the public site assets.
- `src/main.jsx`: site sections, official Google Maps place link, Instagram URL, image selections.
- `src/style.css`: layout, palette, responsive styling.
- `public/images`: optimized WebP copies of the provided images, including cropped supplied logo screenshot.

## Before client launch
The exact address, official Google Maps place link, phone number, serving hours, 10 PM closing time, Poya-day opening, and available dine-in, delivery and reservation services are included. Confirm regular operating days. No fabricated reviews or online booking system. Coffee price list was not supplied, so the supplied menu note is preserved. Verify transcription and menu charges against source materials; any apparent source inconsistencies (e.g. repeated cocktail ingredients) have been retained. Image captions are descriptive, not unverified exact dish identifications. Confirm permission for photographs showing guests. Replace the screenshot-based logo with final artwork if available. Add analytics and conversion tracking only after client approval. No backend, online reservations, payment collection or tracking is included.
