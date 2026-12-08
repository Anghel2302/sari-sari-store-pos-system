# 🏪 Sari-Sari Store POS and Credit (Listahan) System (Android, offline) — Free Capstone / Thesis Reference

A complete, working **Sari-Sari Store POS and Credit (Listahan) app** for Android: tap products to sell, automatic change (sukli), stock that updates itself, a digital listahan for customers who buy on credit (utang) with credit limits and payments, and sales, profit, best seller and low stock reports.
Comes with a **Chapter 1–5 documentation template**, ERD, DFD, flowchart, and user manual.
Free to use as a **reference or starting point** for your capstone or thesis project.

<p align="center">
  <img src="docs/demo.gif" alt="Sari-Sari Store POS demo" width="300">
</p>

## ⬇️ Download

- **Install on a phone:** get the latest `SariSariStorePOS.apk` from [Releases](../../releases/latest) and tap it on an Android phone (Android 5.0+). Allow "Install unknown apps" if asked.
- **Code and documents:** click the green **Code** button → **Download ZIP**, then extract it.

Open the app, tap the ⚙️ gear icon → **Load sample data** to see it with realistic records.

## ✨ Features

| Module | What it does |
|---|---|
| Sell Screen | Products appear as tiles with their price and remaining stock. Tapping a tile adds it to the cart; the bar at the bottom shows the running total. |
| Checkout | The cashier adjusts quantities, chooses Cash or Utang, and enters the cash received. The app shows the change, or warns when the cash is short or the customer is over the credit limit. |
| Receipt | After saving, the receipt shows the items, total, cash, change and profit. It can be shared, and a wrong sale can be voided. |
| Products | The product list shows stock on hand with In stock, Low stock and Out of stock tags and the total stock value. |
| Product Details and Stock History | Each product shows price, cost, profit per unit, markup, units sold in 30 days and every stock movement. |
| Utang (Credit) | The Utang tab shows the total to collect and each customer's balance, with an Over limit tag when needed. |
| Customer Listahan | Each customer has a ledger of credit sales and payments, a Record payment button and a shareable statement. |
| Reports | Reports show sales, gross profit, cash and utang sales, payments collected and transactions for the chosen period, with best sellers, daily sales, sales list, low stock and utang lists, and CSV export. |
| ⚙️ Settings | Business name, backup and restore (share to Messenger or Gmail), sample data for your demo |

Works **fully offline**: every record is saved on the phone. No account, no internet, no server to set up for your defense.

## 📱 Screenshots

<p>
  <img src="screenshots/01-sell.png" width="180">
  <img src="screenshots/02-checkout.png" width="180">
  <img src="screenshots/03-receipt.png" width="180">
  <img src="screenshots/04-products.png" width="180">
  <img src="screenshots/05-product-detail.png" width="180">
  <img src="screenshots/06-restock.png" width="180">
  <img src="screenshots/07-utang.png" width="180">
  <img src="screenshots/08-customer-ledger.png" width="180">
</p>

## 🛠️ How it is built

| Part | File |
|---|---|
| The whole app (screens, logic, reports) | `app/src/main/assets/index.html` (HTML, CSS, JavaScript) |
| Android shell (WebView, share, back button) | `app/src/main/java/ph/freethesis/sarisari/MainActivity.java` |
| Automatic APK build | `.github/workflows/build-apk.yml` (GitHub Actions) |
| Automated tests | `tests/test_app.py` and `tests/flows.py` (Playwright) |

**Try it on a computer:** open `app/src/main/assets/index.html` in Chrome, press F12, then turn on the device toolbar to see it as a phone.

**Build the APK yourself:** fork the repo; every push to `main` builds the APK in the **Actions** tab and publishes it under **Releases**. Or open the folder in Android Studio and press Run.

## 📁 What's inside

```
app/                     Android project (the app is app/src/main/assets/index.html)
documentation/
  Chapter-1-to-5-Template.docx / .pdf   Editable thesis template with guide notes
  User-Manual.docx / .pdf               Step-by-step user manual
  diagrams/                             ERD, Context Diagram, DFD Level 1, System Flowchart
screenshots/             Screens of every main part
tests/                   Automated tests
```

## 📝 About the documentation template

The template already contains the system-specific parts (objectives, scope, ERD, DFD, flowchart, data dictionary, tools, test cases). Parts that **must be your own** are marked with yellow **GUIDE** boxes:

- Background of the study → interview **your** target store
- Chapter 2 (Related Literature and Studies) → write from **real sources you actually read**
- Evaluation results → use **your own** survey data

## ⚠️ Please use this responsibly

This project is meant to help you **learn and build faster**, not to be submitted as-is. Your panel will ask you to explain the code, so study how it works:

- Understand every module before your defense (start with the `F` form handlers in `index.html`, where every record is checked and saved)
- Customize it for your target store and add your own features (barcode scanning with the camera, cloud sync, SMS reminders for utang, Bluetooth receipt printer…)
- Follow your school's rules on using reference code

## 🧰 Built with

HTML5 · CSS3 · Vanilla JavaScript · Android WebView (Java) · localStorage · GitHub Actions

## 📜 License

MIT, free for personal and educational use. See [LICENSE](LICENSE).

---

⭐ If this helped you, give the repo a star and follow the channel for the next free thesis system!
