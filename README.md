# Samarth Fish – Bhigwan Billing System

## Files
- `index.html` – application layout
- `style.css` – application design
- `app.js` – billing, fish management, reports, login and backup logic
- `logo.png` – Samarth Fish logo used on login and printed receipts

## Fish management
Fish Management now contains only a fish-name field and Add Fish button. The fish list displays fish names and delete actions only. No catalog rate is stored.

## Billing
Select a fish, enter weight and rate in the calculator, then add it to the current bill. Weight and rate reset for every new fish selection. The owner enters the rate on each transaction.

## Run
Keep all four files in the same folder and open `index.html` in a modern browser. Existing browser localStorage data is retained; export a backup before clearing browser data.

Default login (unless previously changed): `admin` / `admin123`.


Branding update: The logo.png file has been replaced with the latest Samarth Fish – Bhigwan logo supplied on 28 November 2026. Keep logo.png alongside index.html, style.css, and app.js.

Dashboard update: Added the Samarth Fish – Bhigwan logo and shop name banner at the top of the Dashboard. Keep logo.png in the same folder as index.html.

Sidebar branding update: The supplied Samarth Fish logo is now displayed at the top of the left navigation menu beside the shop name and Bhigwan location. The Dashboard logo banner remains as well. Keep logo.png beside index.html.

Sidebar logo layout: The full Samarth Fish – Bhigwan logo now appears as a wide image at the top of the left navigation menu, above the menu buttons. The small icon/text layout is hidden. Keep logo.png beside index.html.

Latest logo replacement: logo.png is the exact latest Samarth Fish – Bhigwan image supplied by the user. The full logo is used at the top of the left sidebar. Keep logo.png in the same folder as index.html.


Tablet and thermal printer update:
- Sales Analysis Show and Download buttons now have controlled widths and wrap cleanly on tablet screens.
- Receipt print CSS is optimized for 3-inch (76–80mm) thermal paper, with compact logo, typography, margins, and table spacing.
- In the printer dialog, select the 80mm roll/custom paper size, set margins to None, and use 100% or Fit to printable area.
- Very long receipts with many line items may still require more than one physical page depending on the printer driver and roll/page settings.


ONE-PAGE THERMAL BILL:
- Printing and reprinting now use a fit-to-one-page helper.
- The full receipt is scaled to fit a fixed 80mm x 200mm (3-inch roll) page.
- Printer dialog should use 80mm paper width, custom/200mm page length if available, margins None, scale 100%, and disable browser headers/footers.
- For exceptionally long bills, text is automatically reduced to fit the single page.


Tablet/sidebar correction:
- Removed the large logo from the left navigation menu; the sidebar now shows a simple text-only shop name.
- Removed the image/text brand wrapper that was overlapping the Billing navigation area.
- Sales Analysis From and To date fields now use compact, responsive widths and stay within the tablet screen; Show and Download controls have fixed compact widths.


Print screen cleanup fix:
- After printing or closing the print dialog, the hidden receipt HTML and temporary inline positioning/scaling are cleared.
- The billing screen returns to its normal clean layout; the receipt cannot remain over the fish buttons/sidebar.
- Applies to both new bills and reprinted bills.
