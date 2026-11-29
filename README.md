# Samarth Fish – Bhigwan Billing System (Responsive Fix)

## Files
- `index.html` — app layout
- `style.css` — responsive phone, iPad/tablet and desktop layout
- `app.js` — billing, sales, fish management, reports, login and backup
- `logo.png` — supplied Samarth Fish logo

## Responsive changes
- Fixed the shop title wrapping vertically in the tablet navigation.
- iPad/tablet billing now uses a two-column layout so Current Bill remains visible beside fish selection.
- Added a persistent total/print bar on touch-sized tablet screens.
- Kept phone layout stacked with a fixed total/print bar.
- Preserved the existing app data keys and billing logic.

## Run
Keep all four files in the same folder and open `index.html` in a modern browser.
Existing browser localStorage data is retained. Export a backup before clearing browser data.

Default login unless previously changed: `admin` / `admin123`.

## Thermal printing
For an 80mm thermal printer, choose the printer device and its 80mm roll/custom paper size in the print dialog if the driver offers it. The uploaded iPad screenshot shows “No Printer Selected” and A4; that is a printer selection/paper-size setting, not proof that the bill data is missing. AirPrint may not expose custom roll sizes for every printer.
