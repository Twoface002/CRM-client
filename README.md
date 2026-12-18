# CRM Client Portal UI

A browser-based client portal interface for a trading CRM. This repository contains the client-facing HTML, CSS, and JavaScript pages and assets.

## Interface areas

The current page structure includes:

- **Dashboard** — client dashboard interface.
- **Demo account** — demo-account workflow interface.
- **Deposits and files** — deposit-file and document/file pages.
- **Investment / MAM** — investment and MAM-related interface.
- **Partnership** — partnership and IB-related interface.
- **Chat assistant** — client-facing assistant page.
- **Platform information** — platform and informational pages.

These are UI areas represented by repository pages; backend behavior and production integrations depend on the connected services.

## Technology

- HTML
- CSS
- JavaScript
- Browser-based client-side interface

## Repository structure

~~~text
.
├── assets/       # Images and other static assets
├── css/          # Page stylesheets
├── js/           # Client-side scripts
├── pages/        # Portal pages
└── index.html    # Main entry page
~~~

## High-level interface flow

~~~mermaid
flowchart TD
    A[Client opens portal] --> B[Main entry page]
    B --> C[Dashboard]
    B --> D[Demo account]
    B --> E[Deposits and files]
    B --> F[Investment / MAM]
    B --> G[Partnership]
    B --> H[Chat assistant]
    C --> I[Client-side JavaScript]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
    I --> J[Connected backend APIs, where configured]
~~~

## Run locally

Because this repository is a static HTML/CSS/JavaScript interface, you can open index.html in a browser or serve the repository directory with a local static web server.

For example, with Python:

~~~bash
python -m http.server 5500
~~~

Then open http://localhost:5500.

Some portal features may require a configured backend API and valid application credentials. Do not place API secrets or production credentials in browser-side JavaScript.

## Screenshots

Add current, sanitized screenshots to an assets/screenshots/ directory and embed them here when available. Do not include real client names, account numbers, balances, tokens, or other confidential production data.

## Related work

- [Developer profile](https://github.com/Twoface002/Self)
- [CRM backend repository](https://github.com/Twoface002/CRM-backend) — private repository; access is restricted.
- [LinkedIn](https://www.linkedin.com/in/tamizharasan-v-020886268)

## Maintainer

**Tamizharasan** · [GitHub](https://github.com/Twoface002)
