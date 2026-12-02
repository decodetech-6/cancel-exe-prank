# CloudVault Sync — Interactive Browser Simulation

A single-file, mobile-friendly interactive web simulation built with HTML, CSS, and vanilla JavaScript. It mimics an active file-cleanup screen with a **Cancel** button that smoothly dodges pointer and touch attempts before revealing a surprise finish screen.

## Features

- **Realistic Workspace UI:** Clean SaaS-inspired card layout with progress stages, file status messages, and a soft pastel color palette.
- **Unified Pointer & Touch Support:** Built with Pointer Events and `touch-action: none` inside the interaction stage so desktop cursors and mobile touchscreens both behave smoothly without accidental page scrolling.
- **Progressive Button Movement:** The **Cancel** button shifts progressively across early attempts and stays inside safe arena boundaries.
- **Surprise Reveal & Reset:** Stops moving after enough attempts, displays a playful reveal message, confirms that no real files were touched, and lets you restart with one click.
- **Zero Dependencies:** Everything lives inside `index.html` with no backend, database, login flow, or external libraries.

## Live Demo

Once GitHub Pages is enabled on the `main` branch (`/` root), your site will be available at:

`https://decodetech-6.github.io/cancel-exe-prank/`

## How to Run Locally

1. Download or copy `index.html`.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Edge, Safari, Firefox).

## Safety Note

This project is strictly a harmless front-end browser simulation. It never reads, modifies, or deletes any files on your device or cloud account.
## Author & Channel
- **Made by DecodeTech** 
- **YouTube:** https://youtube.com/@decodetech-6?si=2BIvna8Yi17fxctg
