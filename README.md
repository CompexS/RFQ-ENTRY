# RFQ enquiry report

This Next.js application contains a snapshot of `RFQ_ENTRY - Sales.xlsx` for 25 May to 31 December 2026.

## Run locally

1. Install Node.js 20.9 or newer and npm.
2. Run `npm install`, then `npm run dev`.
3. Open http://localhost:3000. Run `npm run build` and `npm start` for a production build.

## Publish

Import this folder into a Next.js hosting provider. The usual build command is `npm run build`; the default Next.js output is sufficient. Deploy only to a private or access-controlled destination if the company data should not be public. All report data is included in the project and visible to anyone who can access the site. This project does not implement login or access control.

## Data and counting

`data/report.json` is a prepared snapshot, not a live connection to Excel. Updating the spreadsheet does not update this application. Enquiry rows are counted once per month, normalized customer/division and full enquiry number. GEM = enquiry starts with GEM. ECIL = CustomerId ECIL. GEM and ECIL are independently deduplicated by full enquiry number within the active filters; the earliest matching occurrence is used. Categories can overlap. Repeat order = enquiry starts RO or contains REPEAT, and a distinct full number including its suffix counts separately. BEL H1 is combined with BEL-H1. All figures are restricted to RFQ dates 25 May–31 December 2026.
