# Spend

A personal expense tracker that runs on your phone like a native app. Built for everyday use in Bangladesh, with BDT as the default currency.

**Live app:** https://susbd07.github.io/Spend/

Spend is a Progressive Web App (PWA). It is a single HTML page with no server and no sign-up. Your personal data stays on your own device.

## Features

**Everyday tracking**
- Add expenses and income with a category, note, date and payment method (Cash, bKash, Nagad, Rocket, Bank, Card)
- Categories suited to Bangladesh, including Groceries, Rent, Bills, Mobile & net, and Zakat, Pujo & donation
- Monthly overview with income, spending, balance and a category breakdown
- Monthly budgets per category, with warnings at 80% and 100%
- Alerts when spending on categories you mark as non-essential grows fast

**Reviews and trends**
- Weekly review (weeks run Saturday to Friday) with a written summary, daily chart and comparison with last week
- Six-month trend of spending versus income

**Currencies**
- BDT by default, plus USD and one custom currency of your choice (any code, symbol and rate)
- Live exchange rates with one tap, or type rates by hand
- Lakh/crore number grouping and an optional Bangla digits mode

**Money**
- Loans: money you lent or borrowed, with due dates, part payments and overdue flags
- Investments: DPS, FDR, Sanchayapatra, stocks, gold, crypto and more, with gain or loss
- Trip history: every completed trip and the amount deducted from your main account

**Trips**
- Create a trip, add shared expenses with a category and comment, and split them equally or by custom amounts
- See who owes whom and mark settlements as paid
- Share a trip with a code so friends can join and add expenses from their own phones
- Complete a trip to deduct your share from your main account in one entry, with full expense details saved in Trip history

**Everything else**
- Light, dark or automatic theme with soft colour palettes
- Works offline once opened
- Export to CSV, back up and restore (file or copied text)

## Install on your phone

**iPhone (Safari)**
1. Open the live app link in Safari.
2. Tap Share, then **Add to Home Screen**, then **Add**.
3. Open the app from the home-screen icon from then on.

**Android (Chrome)**
1. Open the live app link in Chrome.
2. Tap the menu (three dots), then **Install app** or **Add to Home screen**.

The home-screen app and the browser keep separate data, so use one consistently.

## Your data

- Personal expenses, loans, investments and settings are stored on your device only.
- Back up regularly from **Settings > Your data**. Clearing browser data or removing the app deletes your entries unless you have a backup.
- Shared trips are stored in a Firebase Firestore database so that everyone on a trip sees the same data. Anyone who knows a trip code can open that trip, so share codes only with people you trust.
- Visit counts are collected with [GoatCounter](https://www.goatcounter.com), which does not use cookies and does not see your expenses.

## Run your own copy

1. Fork this repository and enable **GitHub Pages** (Settings > Pages > deploy from the `main` branch, root folder).
2. For trip sharing, create a Firebase project with a Firestore database and these rules:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /trips/{code} {
         allow get: if true;
         allow create, update: if request.resource.data.keys().hasOnly(['data'])
           && request.resource.data.data is string
           && request.resource.data.data.size() < 200000;
         allow list, delete: if false;
       }
     }
   }
   ```

3. In `index.html`, replace the Firebase project ID and web API key with your own (search for `spend-tracker-git`).
4. Restrict your API key to your site address in Google Cloud Console, and use the Firebase Spark (free) plan.
5. To use your own analytics, replace the GoatCounter script in `index.html`, or remove it.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app: layout, styles and code |
| `sw.js` | Service worker that lets the app work offline |

## Tech

Plain HTML, CSS and JavaScript with no build step and no dependencies. Data is kept in the browser's local storage. Trip sharing uses the Firestore REST API.

## Invoices (version 2026.11.27-c)
- A 📎 button sits to the right of the Note field in General expenses, trip expenses and project payments.
- Up to 3 files per entry: photos (shrunk to about 200 KB) or PDFs (up to 1 MB).
- Files stay only on your phone (browser storage, not uploaded). They are not part of the normal backup; use Settings > Invoices > Back up invoices.
- In shared trips an invoice is visible only to the person who added it.
- A 📎 mark appears in lists and the Statement; tap it to view, share or save.

## Languages (version 2026.11.27-d)
- English is the default. Settings > Language switches the app to Bengali (বাংলা), Hindi (हिन्दी) or Nepali (नेपाली).
- Digits, month names and weekdays follow the chosen language. The English option is always one tap away.
- Names, notes and categories you type yourself are shown exactly as you typed them.
- PDF exports stay in English for now.
- Translations are built into index.html (no extra files to upload).

## Translated PDFs (v 2026.11.27-e)
With Bengali, Hindi or Nepali selected, PDFs are drawn as page pictures so the letters join correctly. English PDFs are unchanged. The footer stays English ("Spend by Susmoy. Built on GitHub") with page numbers. Text in translated PDFs can't be selected or copied.

`translation-review.csv` lists every screen text in English, Bengali, Hindi and Nepali for a native speaker to check.

## Desktop version (v 2026.11.29-a)
On screens 1000 px wide or more, the same app shows a side menu, an "Add transaction" button at the top, and forms open as centered windows. Phones keep the original layout.

- Shortcuts: **N** add a transaction, **1-5** switch screens, **Esc** close a window.
- Install on a computer: in Chrome or Edge click the install icon in the address bar; in Safari on Mac use File, then Add to Dock.
- Move data between devices: Settings, Back up on one device, then Restore backup from file on the other. Invoices have their own backup and restore.

## Project screen (v 2026.11.30-a)
Items that have payments are shown first, biggest first, with a subtotal per category. Items with no payments are tucked behind **Show all items (N unpaid)**; opening it reveals the unpaid items and the **Add cost item** buttons. A new project with nothing paid opens expanded.

## Wallets (v 2026.11.30-b)
Optional. Settings, then **Set up wallets**, creates **Cash** and **Credit card**; add Bank, Mobile wallet or Debit card any time.

- **Opening balances** are counted from the "Tracking since" date. Older entries never change your balances.
- **Picker:** expenses, income, project payments and trip completion ask which wallet is used and remember your last choice. **Not tracked** keeps the old behaviour (method chips such as bKash).
- **Credit card:** set a limit, statement day and due day. Spending raises what you owe; the card shows owed, available and next due.
- **Pay card bill** and **Transfer money** move money between wallets and do not count as spending.
- **Currencies:** a wallet holds BDT, USD or both. If you spend in a currency the wallet does not hold, it is converted with the saved rate (editable per entry).
- **Warnings:** a gentle note if a wallet goes below zero or a card passes its limit. It never blocks an entry.
- **Set actual balance** records an adjustment so the app matches your real balance.
- **Hide balances** masks every wallet amount.
- Turning wallets off removes balances and transfers; your entries stay.

## Wallets, Round 2: statement matching
Open a wallet and press **Match statement**. Choose the period (cards start at the last statement date), type the balance printed on your statement, and tick the entries that appear on it. The app shows its own balance at the end date, the difference, and how many entries you ticked. If the statement is higher, **Add missing entry** opens a new entry already filled with the difference. **Save check** remembers the result; the wallet then shows "Last statement check" and a ✓ on ticked entries. Everything is manual: no bank files or SMS are read. Translated in Bengali, Hindi and Nepali.

## App lock
Settings → App lock. Optional, off by default. Choose a 4–6 digit PIN and, if your device supports it, Face ID / fingerprint / Touch ID. The app then asks to unlock when you open it, hides its contents in the app switcher, and re-locks after you leave it (immediately, after 1 minute, or after 5 minutes). Five wrong PINs pause tries for 30 seconds. "Forgot PIN?" can remove the lock with Face ID / fingerprint, or erase this device's data (restore from a backup afterwards). The lock settings are kept separately from your data, so they are not included in backups. It is a door lock, not encryption: your phone passcode remains the main protection. Needs the https page (GitHub Pages is fine).
