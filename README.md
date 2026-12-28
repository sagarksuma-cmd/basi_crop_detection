# AgriBloom — Smart Farming Companion

## What Is This Project About?

**AgriBloom** is a simple, friendly web app prototype built to help farmers, students, and home gardeners with everyday growing tasks—all in one place.

With this website, a user can:
- **Get basic crop ideas:** Enter soil nutrient numbers (N, P, K), temperature, and rainfall to see an example crop that might fit those conditions (like rice, maize, millets, or pulses).
- **Track plant-care reminders:** Add plants (indoor, outdoor, vegetables, herbs, or flowers) and save reminders for watering, fertilizing, pruning, or checking for pests.
- **Find nearby soil-testing labs:** Type a town or district to open a Google Maps search for local labs that can properly test soil.
- **Try a demo sign-in and contact form:** Explore how account login and a help/contact center would look in a finished app.

> **Architecture:** This project is **frontend-only** (HTML, CSS, and client-side JavaScript). It has no backend server or database—everything runs directly in your browser.

---

## Contents

- `index.html`: Complete responsive website prototype (HTML, CSS, and JavaScript in one file).
- `README.md`: Project overview, instructions, and notes.

---

## How to Run

1. Open `index.html` in Chrome, Edge, Firefox, or any modern web browser.
2. No installation, build step, or server is required.

---

## Important Notes & Limitations

- **Demo sign-in:** Sign-in/sign-out only saves your name in the browser for display; it is not secure authentication.
- **Local reminders:** Plant reminders are stored in your browser's `localStorage` on that device only (no push notifications or cloud sync).
- **Illustrative crop rules:** Crop suggestions use simple example rules based on temperature and rainfall only—not validated agricultural advice. Always rely on a soil lab report and local agriculture experts for real farming decisions.
- **Soil lab finder:** Opens a Google Maps search in a new tab. Call ahead to confirm services, timings, sample quantities, and fees.
- **Demo contact form:** Displays a confirmation message on the page; it does not send emails or store messages on a server.
- **No live weather:** Weather data is entered manually and is not fetched from an external weather service.

---

## Next Steps for a Production Version

To turn this prototype into a real-world app, connect:
- Secure authentication (e.g., Firebase Authentication or another auth provider)
- A backend server and database for user accounts, reminders, and contact messages
- A live weather API
- A locally validated crop recommendation model based on real soil-test data

---

## Project Team

Lanchana · Poorvi · Shuchith G.

© 2026 AgriBloom — Student project prototype
