# Suya Corner

A simple market book for a small suya and chicken stall. Record each market day's purchases, expenses, sales, debts and leftover stock. It works out the daily drop, each market's profit and the monthly partner split, and exports to Excel, CSV or PDF.

It works offline and installs on your phone like an app. All records stay on the phone; nothing is sent anywhere. A 4-digit entry code keeps casual eyes out (it is not strong security).

## Put it online with GitHub Pages (one time, about 10 minutes)

1. **Make a GitHub account** at github.com (free).
2. Tap **+ → New repository**.
   - Name: `suya-corner`
   - Visibility: **Public** (GitHub Pages is free for public repos). Your records are NOT uploaded. They stay on your phone. Only the app's code (and the Aug–Nov starting summaries) is public.
   - Tick **Add a README file**, then tap **Create repository**.
3. Tap **Add file → Upload files**. Drag in all the files from this folder:
   - `index.html`, `sw.js`, `manifest.webmanifest`
   - `icon-180.png`, `icon-192.png`, `icon-512.png`
   - `README.md` (this file, which replaces the default one)
   Then tap **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment* choose:
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)**
   Then tap **Save**.
5. Wait 1–2 minutes. Your app is at:
   **`https://YOUR-USERNAME.github.io/suya-corner/`**

## Install on your phone

- **Android (Chrome):** open the link, tap **⋮ → Add to Home screen / Install app**.
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

Open it once while online. After that it opens without internet. Also tap **Excel** once while online so the Excel tool gets saved on the phone.

## Your data — important

- Records are saved **on that phone only**, inside the browser.
- **Settings → Download backup** every week or two. Send the file to yourself on WhatsApp or save it to Google Drive.
- New phone, or the browser was cleared? Open the app, then **Settings → Restore from backup**.
- Don't use "Clear browsing data / site data" for this site without a backup.

## Exports

On the **Month** tab (one month) or the **All months** tab (everything):

- **Excel**: a *Record Sheet* (Days, Date, Business Type, Chicken Type, Quantity Bought, Unit Cost, Expense, Total Sales, Debts, Remaining Stock, Drop, Market Profit), plus one sheet per month in the old layout (profit list, debts, sharing formula, rent, shares, take home).
- **CSV**: the same content as plain text.
- **PDF**: opens the print screen. Choose **Save as PDF**.

## Updating the app later

Upload the new `index.html` the same way, overwriting the old one. In `sw.js`, change `suya-corner-v1` to `v2`, `v3` and so on, so phones pick up the new version. Your records are not affected.
