# DailyMotion

Minimalist web app for patients to log daily activities and rate symptoms, helping physiotherapists understand how load affects patients between sessions.

**Live demo:** https://imaginative-kelpie-a5cad1.netlify.app

## Why

Between two physiotherapy appointments, therapists usually know very little about how a patient's everyday activities affect their symptoms. DailyMotion gives patients a simple, low-effort way to track this and gives therapists a structured overview.

## Features

- **Daily entry:** log several activities per day, each with its own traffic-light rating (green / yellow / red = better / same / worse after the activity)
- **Symptom tracking:** record individual symptoms (e.g. swelling) and rate each one on a 0–10 scale
- **Calendar view:** completed days are marked with a checkmark and can be opened to review the entry
- **Charts:** one chart per symptom to see trends over time
- **Guide page:** short explanation of load management in everyday life ("understanding load in daily life")
- **Demo account:** pre-filled month of example data so the app can be explored right away
- Clean, minimalist design

## Status

Early-stage prototype. Not a medical device, and not intended for real patient data yet.

## Roadmap

- Therapist view with an overview of several patients
- Export of entries (e.g. PDF/CSV) for appointments
- Documentation and contribution guide
- Testing with students and clinicians

## Tech stack

- Single-file web app: plain HTML, CSS and JavaScript (no framework, no build step)
- Charts drawn as inline SVG
- Data stored locally in the browser (`localStorage`), no backend
- Responsive, supports light and dark mode
- UI language: German

## Getting started

1. Download `index.html`
2. Open it in any modern browser (or host it on any static host, e.g. Netlify, GitHub Pages)
3. Explore with the demo account: username `Anna`, password `Physio2026`, or create your own account

## Privacy and limitations

All data stays in the browser of the device and is never sent to a server. Accounts and login are client-side only and are meant for demonstration, not for real patient data.

## Contributing

Ideas, feedback and contributions from physiotherapists, students and developers are very welcome. Feel free to open an issue.

## License

MIT, see [LICENSE](LICENSE).
