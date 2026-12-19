# SAP project documents

The SAP index is `public/sap/index.html`, served at `/sap/`.

Add approved PDF files under `public/sap/`, using lowercase underscore-separated names, e.g. `fleet_fuel_card.pdf` and `equipment_rental.pdf`. Replace the corresponding status paragraph in the index with an ordinary link to `/sap/<filename>.pdf` and optionally a second link with the `download` attribute.

Preserve project and team credits. Confirm final document selection before publishing. The current index intentionally has no links to missing PDFs.

Vercel serves filesystem assets before the SPA fallback. Unknown `/sap/` paths return 404, so missing PDFs do not accidentally serve the portfolio HTML.
