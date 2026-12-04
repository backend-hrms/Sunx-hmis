# SUNX HMIS Local Demo

A browser-based prototype with fictional sample data and localStorage persistence.

## Run locally
1. Install Node.js on a computer, or open this folder in GitHub Codespaces.
2. In the terminal, run:
   `python3 -m http.server 8000`
3. Open:
   `http://localhost:8000`

For iPhone-only testing, upload `index.html` to a GitHub repository and use GitHub Codespaces or another development environment with a forwarded port. The forwarded preview URL is not the same as localhost on your iPhone.

## Included demo modules
Dashboard, patients, OPD, IPD/beds, emergency, clinical records, laboratory, radiology, pharmacy, billing, staff/roles, reports, JSON backup/restore and CSV export.

## Important limitations
This is a UI/workflow prototype, not a production HMIS. Data stays in the current browser's localStorage. It has no real authentication, backend, PostgreSQL, multi-hospital isolation, permission enforcement, audit trail, encryption, ABDM integration, medical-device integration, or validated clinical decision support. Use only fictional data. Do not enter patient-identifiable or clinical data.
