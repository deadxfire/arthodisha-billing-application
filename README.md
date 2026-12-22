# ArthoDisha — Enterprise Billing, Inventory & GST ERP

> **Smart Billing. Complete Control.**  
> Developed by **Arindam Makar** ([@deadxfire](https://github.com/deadxfire))

**ArthoDisha** is a fast, 100% keyboard-driven native Windows desktop billing, inventory, GST compliance, and accounting application built for retail shops, supermarkets/shopping malls, wholesalers, and pharmacies/medical stores.

---

## Key Features

### 1. Enterprise GST & Non-GST Billing
- **Dual Mode Support:** Switch seamlessly between **GST Billing** and **Non-GST Billing** in **Settings**. When Non-GST is active, extra tax columns and GST sections stay cleanly hidden.
- **Tax Pricing Modes:** Supports both **With GST (Inclusive Back-Calculation)** and **Without GST (Exclusive Add-On)** pricing.
- **Complete GST Calculation & Compliance:**
  - Automatic intra-state (**CGST + SGST**) and inter-state (**IGST**) breakdown based on state codes and **HSN/SAC** codes.
  - **GST Compliance & Returns Module:** Generate **GSTR-1**, **GSTR-3B**, **HSN Summary**, GSTIN verification, E-Invoice / E-Way Bill readiness above configurable threshold amounts.
- **Multi-Mode Retail / POS / Pharmacy Ready:**
  - **General Retail / Wholesale**
  - **Shopping Mall / Supermarket POS** (Hold Cart, Recall Held Carts, Quotations, Cashier POS Shift & Z-Report, Cash Drawer trigger, weighing-scale barcodes)
  - **Medicine Shop / Pharmacy ERP** (Batch & Expiry tracking, near-expiry warnings, block expired medicine sales)

### 2. Fast Keyboard-First Billing & Lot Pricing
- **Multiple Stock Lots with Different Purchase/Selling Prices:** Maintain separate stock lots per product with independent purchase cost and selling rate. During billing, choose which lot/price to bill from without exposing purchase costs to cashiers.
- **Dedicated Fast Stock Entry (`Ctrl+7`):** Dedicated billing-style keyboard screen to rapidly add new stock lots with supplier linking, purchase price, selling price, batch, and expiry.
- **Price Protection & Margin Alerts:** Blocks selling below purchase price unless explicitly permitted, with real-time margin warnings during billing.
- **Customizable Bonus Coins / Loyalty:** Admin-configurable coin name, earn mode (% of bill or per-spend), redemption caps, validity period, and active date windows.
- **All-Printer Output:**
  - Professional compact **A4 / A5** GST & Non-GST bills and PDF exports
  - **58mm / 80mm ESC/POS** thermal receipts with UPI QR code
  - **ESC/P Dot Matrix** (80 / 132 col)
  - **TSPL / ZPL** barcode & price tag labels

### 3. Customers, Suppliers, Payments & Ledgers
- **Instant Live Customer Search (`F3` / `Ctrl+F`):** Search by Name, Customer Code, or Phone Number; jump straight to quick customer creation (`Alt+C`) if not found; clear alerts for inactive/blocked customers.
- **Supplier Management & Claims:** Full supplier directory, purchase entries, supplier payments, damage/expiry returns, and debit notes.
- **Payment Management & Reconciliation:** Support full, partial, multi-invoice settlement, customer advances, refunds, reversals, split payments, and full customer ledger reconciliation.
- **Sales Returns & Credit Notes (`Ctrl+R`):** Restores stock accurately and tracks credit notes, voided bills, and customer balance adjustments cleanly.

### 4. Security, Encryption, Backup & Offline Licensing
- **AES-256 Machine-Locked Encrypted SQLite Vault (WAL):** Local business data is encrypted for the host machine; backups (`.hxbak`) support verified restore on the same machine or authorized recovery across computers.
- **Role-Based Access Control & Audit Trail:** Granular permissions across Admin, Manager, Billing Operator, Inventory Operator, Accountant, and custom roles with full audit logging (invoices, edits, voids, price/discount overrides, stock adjustments, settings, logins).
- **Local & Google Drive Cloud Backups:** Manual, startup, daily, and weekly automated SQLite-safe backups (`.hxbak`) plus Google Drive OAuth sync.
- **100% Offline Licensing:** Built-in 15-day automatic trial and signed offline `.hxlic` activation file support with zero internet dependency for daily operations.

---

## Keyboard Navigation Shortcuts

ArthoDisha is engineered so operators can work top-to-bottom without touching the mouse:

### Global & Screen Navigation
| Shortcut | Action |
| --- | --- |
| `Alt + G` or `Ctrl + G` | Open Quick **Go To** Screen Switcher |
| `Alt + Left` / `Esc` | Go Back in Screen History |
| `Alt + Right` | Go Forward in Screen History |
| `Ctrl + B` | Jump to **New Billing** |
| `Ctrl + 7` | Open Fast **Add Stock** Screen |
| `Alt + 1..9`, `Alt + 0` | Jump to Core Screens (Dashboard through Suppliers) |
| `Ctrl + 1` .. `Ctrl + 6` | Payments, Expenses, Analytics, Reports, Backup, Users |
| `Ctrl + F` | Focus Search Box on Active Screen |
| `F1` | Open Keyboard Shortcuts Guide |
| `F5` | Refresh Current Screen |
| `F11` / `F12` | Toggle Full Screen / Open Settings |
| `Ctrl + L` / `Ctrl + Shift + L` | Lock Session / Switch User |

### Billing Screen Flow
| Shortcut | Action |
| --- | --- |
| `F2` | Focus Invoice Date (`Enter` moves to Customer Search) |
| `F3` or `Ctrl + F` | Focus Customer Search (`Up`/`Down` + `Enter` selects) |
| `Alt + C` / `Alt + W` | Quick Add Customer / Select Walk-In Customer |
| `F4` | Focus Product / Code / Barcode Search |
| `F7` or `Shift + Enter` | Jump to Invoice Discount (`Enter` steps to Payment → Save) |
| `F8` | Override Selected Line Price |
| `F6` / `Alt + K` / `Alt + U` / `Alt + V` | Focus Payments / Full Cash / Credit / Use Customer Advance |
| `Alt + P` | Split Payment |
| `F9` / `Ctrl + S` / `Ctrl + Enter` | Save Invoice |
| `Ctrl + P` / `Ctrl + N` | Print Invoice / Start New Invoice (post-save) |

---

## Application Updates (via GitHub Releases)

ArthoDisha checks this GitHub repository's **Releases** for newer versions — no external auto-updater background daemon is installed:

1. **Automatic Startup Check:** When enabled in **Settings → Behaviour & Updates → Automatically check for updates in the background**, ArthoDisha queries the GitHub Releases API (`releases/latest`, or `/releases` when the **Beta** channel is selected) after launch.
2. **Manual Check Anytime:** Go to **Keyboard & About → Check for Updates (GitHub)** in the top menu bar, or open **Settings → Behaviour & Updates → Check for Updates Now**.
3. **Browser Download & Manual Installation:**
   - When a newer release version is published on GitHub, ArthoDisha **automatically opens your default web browser** to start downloading the Setup installer (`ArthoDisha-Setup-*.exe`) and shows a notification dialog.
   - Once the download finishes in your browser:
     1. **Close ArthoDisha** (the installer will also close a running instance if needed).
     2. **Run the downloaded `ArthoDisha-Setup-*.exe` manually** to complete the upgrade.
   - Your existing **database, backups, license files, and settings are automatically preserved** during upgrades.

---

## Publishing a Release (Maintainer Guide)

To push an update so existing ArthoDisha installations detect and download it:

1. Increment `<Version>`, `<AssemblyVersion>`, `<FileVersion>`, and `<InformationalVersion>` in `Directory.Build.props` (and update `#define MyAppVersion` in `installer/ArthoDisha.iss`).
2. Build the installer (`ArthoDisha-Setup-<version>.exe`).
3. Create a GitHub Release on `deadxfire/arthodisha-billing-application` with tag `v<version>` (for example, `v1.0.1`) and attach `ArthoDisha-Setup-<version>.exe` as a release asset.
4. Existing ArthoDisha users with internet access will detect `v<version>`, open their browser to download the `.exe` setup directly, and install it manually.
