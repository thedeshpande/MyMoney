# MyMoney — Offline Personal Finance Control Centre

**MyMoney** is a **100% offline-first, privacy-focused Progressive Web App (PWA)** built to give you complete control over your personal finances. It runs directly in your browser on Android, iOS, Windows, and Mac with **no backend server, no subscription, and no mandatory cloud account**.

All your financial data stays locally on your device (`localStorage`) unless you explicitly export a backup (JSON/CSV/PDF) or sync it to your own **Google Drive**.

---

## Table of Contents

1. [Key Features](#1-key-features)
2. [Core Accounting Rules & Formulas](#2-core-accounting-rules--formulas)
3. [Prerequisites & Files Required](#3-prerequisites--files-required)
4. [Deploy on GitHub Pages](#4-deploy-on-github-pages)
5. [Install as an App (Phone & Laptop)](#5-install-as-an-app-phone--laptop)
6. [How to Use: Module-by-Module](#6-how-to-use-module-by-module)
7. [Security: 4-Digit PIN Lock](#7-security-4-digit-pin-lock)
8. [Backups & Google Drive Sync Setup](#8-backups--google-drive-sync-setup)
9. [Important Things to Remember](#9-important-things-to-remember)
10. [Updating Your App & Troubleshooting](#10-updating-your-app--troubleshooting)

---

## 1. Key Features

### Responsive Design & Themes
* **Cross-Platform Layout:** Adapts automatically from **phone** (mobile nav) to **tablet** (2-column grids) to **laptop/desktop** (full sidebar dashboard).
* **Themes:** Supports **Light** and **Midnight Navy Dark** themes with crisp Emerald accents.

### Overview Dashboard
* **Hero KPIs:** Live **Net Worth**, **Available Balance**, **Safe-to-Spend**, and **Monthly Net Savings**.
* **Visual Charts:** 6-month Cash Flow chart and Expense Category Donut chart.
* **Quick Glance:** Budget progress bars, recent transactions, upcoming bills, and pending lending.

### Full Personal Finance Modules
* **Transactions:** Fast entry for **Income**, **Expense**, **Transfer**, **Lending**, **Borrowing**, and **Investment**, complete with search and filters.
* **Accounts:** Manage Bank, Salary, Savings, Cash, Credit Cards, FDs, RDs, Loans, and other assets/liabilities with a **Quick Transfer** shortcut.
* **Budgets & Salary Allocation:** Set monthly category budgets with overspending warnings and plan your salary split (**Needs / Wants / Savings / Investments / Emergency Fund**).
* **Bills & Recurring:** Track rent, electricity, internet, mobile, subscriptions, insurance, EMIs, and salary credits — with **`+ Add Custom Section`** support.
* **Lending & Borrowing:** Track receivables/payables, record partial repayments, and launch pre-filled **SMS / WhatsApp** reminders.
* **Investments:** Manually track invested amount vs. current value across Mutual Funds, SIP, FD, RD, Stocks, and **custom sections**.
* **Goals:** Track savings targets with progress bars and **`+ Add Custom Section`** support.
* **Reports & Exports:** Monthly summaries, savings rate insights, **Export CSV (Excel)**, and **Print / Save PDF**.

### Security & Backups
* **4-Digit PIN Lock:** Local privacy lock stored safely on your device.
* **Offline Local Backup:** One-click **Export JSON** and **Import JSON**.
* **Google Drive Backup & Restore:** Saves versioned backups into a dedicated **`MyMoney Backups`** folder (`mymoney_YYYY-MM-DD_v1.json`, `v2`, `v3`, etc.).

---

## 2. Core Accounting Rules & Formulas

MyMoney enforces clean accounting rules so your Net Worth and Monthly Expenses are never distorted:

* **Transfers are neutral:** Transfers between your own accounts (including Savings Transfers and Credit Card Bill Repayments) are **never** counted as income or expenses.
* **Credit Card Purchases:** Counted **once** as an expense when you make the purchase; paying the credit card bill later is recorded as a neutral transfer.
* **Lending & Borrowing:** Lending creates a **receivable** (not an expense); borrowing creates a **liability** (not income).
* **Investments:** Contributions are tracked separately from everyday consumption expenses.

### Safe-to-Spend Formula
Click **Formula** on the Safe-to-Spend card in the Overview to inspect the live calculation:

$$\text{Safe-to-Spend} = \text{Available Liquid Balance} - \text{Upcoming Bills} - \text{Planned Savings} - \text{Emergency Reserve}$$

---

## 3. Prerequisites & Files Required

### Prerequisites
* A free **GitHub account** (to host via GitHub Pages over HTTPS).
* A modern browser (**Google Chrome** or **Microsoft Edge** recommended).
* *(Optional)* A **Google Cloud Console** project (free) if you want **Google Drive Backup & Restore**.

### Required Files (Keep All in the Root Folder)
Upload these 4 files to the **root** of your `MyMoney` GitHub repository:

| File | Purpose |
| :--- | :--- |
| `index.html` | The complete application (HTML, CSS, charts, and JS in one file). |
| `manifest.json` | App name, theme color, and icon configuration for PWA installation. |
| `sw.js` | Service Worker for offline caching and instant loading. |
| `icon.jpg` *(or `icon.png`)* | Your app icon image. *(Ensure the filename and MIME type match across `index.html`, `manifest.json`, and `sw.js`.)* |

---

## 4. Deploy on GitHub Pages

1. Create a GitHub repository named **`MyMoney`**.
2. Upload `index.html`, `manifest.json`, `sw.js`, and your icon file to the **root** folder.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Branch**, select **`main`** and folder **`/ (root)`**.
5. Click **Save** and wait ~1–2 minutes until the deployment turns green.
6. Your live app URL will be:
   ```text
   https://<your-username>.github.io/MyMoney/
   ```

---

## 5. Install as an App (Phone & Laptop)

### Android (Chrome)
1. Open your GitHub Pages URL in **Google Chrome**.
2. Tap the **⋮ (three dots)** menu → **Add to Home screen → Install**.
3. MyMoney opens full-screen from your home screen and works completely offline.

### Windows 11 / Mac (Chrome or Edge)
1. Open your GitHub Pages URL in **Chrome** or **Edge**.
2. Click the **Install icon** on the right side of the address bar (or **⋮ → Save and share → Install**).

---

## 6. How to Use: Module-by-Module

1. **Set Up Accounts First:** Open **Accounts** and add your bank accounts, cash, credit cards, and savings with their current opening balances.
2. **Record Daily Activity:** Use **Transactions** to log Income, Expenses, Transfers, Lending, Borrowing, or Investments.
3. **Plan Your Month:** Use **Budgets & Salary Allocation** to set spending limits and divide your monthly income.
4. **Track Recurring Items:** Add rent, utilities, EMIs, and subscriptions under **Bills & Recurring**. Use **`+ Add Custom Section`** anytime you need a new group.
5. **Monitor Wealth & Targets:** Update current values in **Investments** and track progress bars in **Goals**.
6. **Review & Export:** Visit **Reports** for monthly summaries, **Export CSV (Excel)**, or **Print / Save PDF**.

---

## 7. Security: 4-Digit PIN Lock

1. Go to **Settings → App PIN Lock**.
2. Toggle it **ON** and set a **4-digit PIN**.
3. Tap **Lock Now** anytime you want to lock the screen.
4. The PIN is stored **locally on your device** — clearing browser site data resets both the PIN and local storage.

---

## 8. Backups & Google Drive Sync Setup

### Option A: Offline Local Backup (No Setup)
* **Export JSON:** Downloads a complete backup file to your device.
* **Import JSON:** Restores your entire MyMoney workspace from a saved `.json` file.

### Option B: Google Drive Backup (2-Minute Setup)
Backups are stored inside your **`MyMoney Backups`** folder on Google Drive as **`mymoney_YYYY-MM-DD_v1.json`**. Backing up multiple times on the same day automatically bumps the version (`v2`, `v3`, etc.).

1. Open [**Google Cloud Console**](https://console.cloud.google.com/) and create a project.
2. Go to **APIs & Services → Library** → search for **Google Drive API** → click **Enable**.
3. Go to **OAuth consent screen** → choose **External** → set status to **Testing** → add your Gmail address under **Test users** → **Save**.
4. Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID → Web application**.
5. Under **Authorized JavaScript origins**, add your base origin **only** (no trailing slash, no repo path):
   ```text
   https://<your-username>.github.io
   ```
6. Under **Authorized redirect URIs**, add your full app URL:
   ```text
   https://<your-username>.github.io/MyMoney/
   ```
7. Copy the generated **Client ID** (`...apps.googleusercontent.com`) and paste it into **Settings → Google Drive Backup** in MyMoney.

> **Privacy Scope:** MyMoney uses `https://www.googleapis.com/auth/drive.file`, meaning it can only access the backup folder and files it creates — never the rest of your Google Drive.

---

## 9. Important Things to Remember

* **Device-Local Storage:** Data saved on your phone stays on your phone; data on your laptop stays on your laptop. Use **Google Drive Backup/Restore** or **Export/Import JSON** to sync between devices.
* **Back Up Before Clearing Browser Data:** Clearing cookies/site data in your browser will erase local storage. Always export a backup first.
* **Reuse One Client ID Across Apps:** If you also use **HisabBook** on the same GitHub Pages origin, you can reuse the **same working Client ID** in both apps — each app saves neatly into its own separate Drive folder (`MyMoney Backups` vs. `HisabBook Backups`).

---

## 10. Updating Your App & Troubleshooting

### Code changes aren't showing up after pushing to GitHub
The Service Worker (`sw.js`) caches your old `index.html` for offline speed:
1. Bump `CACHE_NAME` in **`sw.js`** (e.g., `'mymoney-v1'` → `'mymoney-v2'`).
2. Wait ~1 minute for GitHub Pages to finish deploying.
3. **On Laptop (Chrome):** Press **`Ctrl + Shift + R`**. If needed, open **`F12` → Application → Service Workers → Unregister**, then refresh.
4. **On Phone:** Close the app completely from recent apps and reopen it **twice**.

### Google Drive Backup Troubleshooting
* **`Error 403: access_denied`:** Add your Gmail address under **OAuth consent screen → Test users** in Google Cloud Console.
* **`origin_mismatch` / `redirect_uri_mismatch`:** Verify **Authorized JavaScript origins** is `https://<your-username>.github.io` (no trailing slash) and **Authorized redirect URIs** matches the exact case-sensitive URL in your address bar.
* **Popup doesn't appear:** Make sure you have an active internet connection and aren't blocking popups for your GitHub Pages site.

---

**License / Usage:** Free for personal use. Keep your backups safe!
