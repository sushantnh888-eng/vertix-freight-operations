# Vertix Global Logistics UI demo

This repository contains the supplied single-file Vertix freight and operations interface (`index.html`).

## Demo behavior

- The sign-in and account-creation screens are demo navigation only. They do not collect email addresses or passwords, authenticate users, or create accounts.
- The Operations button opens an embedded interface. This upload does not include the backend, database migration, or environment configuration needed to authenticate admin access or save operations data. Do not enter a real operations key in this demo.
- The freight quote form and its configured external webhook URL remain in the page and are visible in this public repository. Treat the endpoint as public; replace or rotate it if it should not receive unsolicited submissions. Do not send real customer data through this demo.
- The page loads fonts and Tailwind CSS from external CDNs.

Open `index.html` in a browser to preview the interface. A production deployment requires the application's backend and protected service configuration; do not put secrets in frontend code or commit populated environment files.
