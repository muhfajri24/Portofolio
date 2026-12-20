# Muhammad Fajri — Portfolio

Public website: https://muhfajri24.github.io/Portofolio/

The published GitHub Pages site uses the root `index.html`, `style.css`, `script.js`, and `Profile.jpeg`. Laravel files are retained as a separate implementation; they are not executed by GitHub Pages.

## December 2026 refresh

- Responsive forest-green editorial layout with a portrait, concise introduction, experience, education, skills, and contact details.
- Indonesian and English content with 16 curated projects across four disciplines.
- Selected work: Customer Churn Prediction, TRIPIN, and FinPay API.
- Category filters, project search, keyboard focus indicators, skip link, and reduced-motion support.
- Project counts match the displayed collection. Development and simulation status is explicit.

TRIPIN uses rule- and constraint-based planning; it is not presented as a trained AI model. The QR ordering demo uses simulated payments. Classification of labels derived from clustering is distinguished from real-world financial risk prediction.

## Preview

Serve the repository root with any static HTTP server, then open `index.html`. No build is required for the published site.

For the separate Laravel implementation, install its dependencies and run `php artisan serve`.

## Publishing

Pushes to `main` trigger `.github/workflows/deploy-pages.yml`. Check the Actions result before treating a change as published.

Content is curated from repository documentation, not automatically synchronized with GitHub.
