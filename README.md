<div align="center">

<!-- Animated 24K Gold Hero Banner -->
<img src="public/readme/gold-hero-banner.svg" width="100%" alt="GoldFlow Jewellery Shop ERP & POS Hero Banner" />

<br><br>

<!-- Gold-Themed Feature Badges -->
![GOLDFLOW ERP](https://img.shields.io/badge/👑%20GOLDFLOW-ERP%20%26%20POS-B45309?style=for-the-badge&labelColor=0F172A)
![24K LIVE RATES](https://img.shields.io/badge/✨%2024K%20%7C%2022K%20%7C%2018K-LIVE%20GOLD%20SYNC-D97706?style=for-the-badge&labelColor=0F172A)
![QR ESTIMATE](https://img.shields.io/badge/📱%20QR%20SCANNER-ESTIMATE%20%26%20TAGS-F59E0B?style=for-the-badge&labelColor=0F172A)
![SOCKET.IO SYNC](https://img.shields.io/badge/⚡%20REAL--TIME-SOCKET.IO%20POS-FBBF24?style=for-the-badge&labelColor=0F172A)
![2026 EDITION](https://img.shields.io/badge/💎%202026-LUXURY%20EDITION-78350F?style=for-the-badge&labelColor=0F172A)

### ✨ A Next-Generation QR-Powered Jewellery Showroom ERP & Point-of-Sale System ✨

**GoldFlow** is an enterprise-grade Jewellery Shop Management ERP & POS platform engineered with **Node.js, Express, Sequelize (MySQL), and Socket.IO**. Designed with a signature **24K Royal Gold & Obsidian** aesthetic, it unifies live bullion rate synchronization, barcode/QR ornament scanning, instant mobile Owner discount approvals, Old Gold exchange valuation, and multi-mode Cashier checkout.

</div>

<img src="public/readme/gold-divider.svg" width="100%" alt="Gold Divider" />

## ⚡ Real-Time Showroom Workflow

<div align="center">
  <img src="public/readme/gold-workflow-anim.svg" width="100%" alt="GoldFlow Real-Time Multi-Role Showroom Workflow" />
</div>

<img src="public/readme/gold-divider.svg" width="100%" alt="Gold Divider" />

## 🔐 Demo Login Credentials (Username & Password)

Use the **one-click Quick Role Login chips** directly on the Sign-In screen or enter the demo credentials below to explore each showroom role:

| Role Badge | Username | Password | Showroom Portal & Access Privileges |
| :--- | :---: | :---: | :--- |
| ![ADMIN](https://img.shields.io/badge/⚙️%20ADMIN-78350F?style=flat-square&labelColor=0F172A) | `admin` | `password123` | **Full ERP Control** — Ornament Inventory, Staff Accounts, Suppliers, Purchase Bills, Store Settings & Security Audit Logs |
| ![OWNER](https://img.shields.io/badge/👑%20OWNER-D97706?style=flat-square&labelColor=0F172A) | `owner` | `password123` | **Owner Command Center** — Live Revenue Analytics, Mobile QR Estimate Scan, Real-Time Discount Approvals & Gold Rate Control |
| ![SELLER 1](https://img.shields.io/badge/🛒%20SELLER%201-F59E0B?style=flat-square&labelColor=0F172A) | `seller1` | `password123` | **Jewellery POS Desk** — Barcode/QR Tag Scanning (`GFJ...`), Live Weight Pricing, Thermal/A4 Estimate Slips & Discount Requests |
| ![SELLER 2](https://img.shields.io/badge/🛒%20SELLER%202-F59E0B?style=flat-square&labelColor=0F172A) | `seller2` | `password123` | **Jewellery POS Desk** — Customer Directory, Ornament Billing & Old Gold Exchange Valuation |
| ![SELLER 3](https://img.shields.io/badge/🛒%20SELLER%203-F59E0B?style=flat-square&labelColor=0F172A) | `seller3` | `password123` | **Jewellery POS Desk** — Fast POS Billing & QR Estimate Slip Generation |
| ![CASHIER](https://img.shields.io/badge/💵%20CASHIER-10B981?style=flat-square&labelColor=0F172A) | `cashier` | `cashier123` | **Cash Counter Checkout** — Scan Approved Bill QR (`GF-...`), Collect Cash / UPI / Card / Split Payments & Recover Customer Dues |

<img src="public/readme/gold-divider.svg" width="100%" alt="Gold Divider" />

## 🗄️ Pre-Loaded Demo Database (All 20 MySQL Tables)

This repository includes a complete **20-table MySQL Demo Database** pre-populated with realistic 22K/24K/18K gold & silver ornaments, live market rates, suppliers, customers, purchase invoices, completed & approved sales, old gold exchanges, advance bookings, and staff accounts:

| Database Asset | Purpose & Contents |
| :--- | :--- |
| 📄 **[`demo_database.sql`](demo_database.sql)** | **Complete Ready-to-Import SQL Dump** — Creates `goldflow` DB, all 20 tables, and inserts full demo data & login accounts |
| 📄 **[`goldflow_database_setup.sql`](goldflow_database_setup.sql)** | **Clean Schema + Demo Users Setup** — Creates all 20 tables and seeds default role accounts |
| 📄 **[`goldflow_workbench_all_tables.sql`](goldflow_workbench_all_tables.sql)** | **MySQL Workbench Query Suite** — Ready-to-run analytical & relational JOIN reports across all 20 tables |
| ⚙️ **[`seed_all_20_tables.js`](seed_all_20_tables.js)** | **Automated Node.js Seeder** — Run `npm run seed` to populate all 20 tables programmatically |

> 💡 **Zero-Config Auto-Seed on Startup:** Even if you start the server on an empty `goldflow` MySQL database, `server.js` automatically synchronizes all 20 Sequelize models and seeds the demo users, gold rates, shop settings, suppliers, jewellery stock, and customers!

<img src="public/readme/gold-divider.svg" width="100%" alt="Gold Divider" />

## 💎 Core ERP & POS Highlights

<table>
  <tr>
    <td width="50%">
      <h3>📈 Live Bullion Rate & Pricing Engine</h3>
      <ul>
        <li>Supports <b>24K, 22K (916), 18K Gold</b> &amp; <b>Silver (999 / 925)</b>.</li>
        <li>Dynamic pricing formula: <code>(Net Weight × Gold Rate) + Making Charge (% / Per Gram / Fixed) + Wastage + Stone Charge + 3% GST</code>.</li>
        <li>Auto-sync scheduler with instant Socket.IO rate broadcast across all POS counters.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>📱 Universal QR Scanner & Mobile Estimates</h3>
      <ul>
        <li>Generates print-ready <b>Estimate Slips</b> embedded with unique invoice QR codes (<code>GF-2026-...</code>).</li>
        <li>Owners can scan any customer's estimate slip QR from their phone to inspect item breakdowns and <b>Approve / Modify Discounts</b> live.</li>
        <li>Cashiers scan the same QR to open the payment counter instantly.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>🔄 Old Gold Exchange & Custom Advances</h3>
      <ul>
        <li>Records customer old gold purity, gross/net weight, and melting/wastage deductions.</li>
        <li>Automatically deducts old gold credit from new jewellery bills.</li>
        <li>Tracks customer advance bookings (<code>ORD-...</code>) and pending due recovery.</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🏛️ Complete 20-Table Relational Architecture</h3>
      <ul>
        <li><b>Core POS:</b> <code>Users</code>, <code>Jewelleries</code>, <code>Customers</code>, <code>Sales</code>, <code>SaleItems</code>, <code>DiscountRequests</code>, <code>GoldRates</code></li>
        <li><b>Supply &amp; Ledger:</b> <code>Suppliers</code>, <code>Purchases</code>, <code>PurchaseItems</code>, <code>Payments</code>, <code>AdvancePayments</code></li>
        <li><b>Operations:</b> <code>GoldExchanges</code>, <code>SalesReturns</code>, <code>SalesReturnItems</code>, <code>Expenses</code>, <code>AuditLogs</code>, <code>Notifications</code>, <code>Settings</code>, <code>InvoiceSequences</code></li>
      </ul>
    </td>
  </tr>
</table>

<img src="public/readme/gold-divider.svg" width="100%" alt="Gold Divider" />

## 🛠️ Technology Stack (GoldFlow Theme)

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-0F172A?style=for-the-badge&logo=nodedotjs&logoColor=FBBF24&labelColor=78350F)
![Express.js](https://img.shields.io/badge/Express.js-0F172A?style=for-the-badge&logo=express&logoColor=FDE68A&labelColor=92400E)
![MySQL](https://img.shields.io/badge/MySQL%20Database-0F172A?style=for-the-badge&logo=mysql&logoColor=FBBF24&labelColor=B45309)
![Sequelize ORM](https://img.shields.io/badge/Sequelize%20ORM-0F172A?style=for-the-badge&logo=sequelize&logoColor=FDE68A&labelColor=D97706)
![Socket.IO](https://img.shields.io/badge/Socket.IO%20Live-0F172A?style=for-the-badge&logo=socketdotio&logoColor=FBBF24&labelColor=B45309)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=FDE68A&labelColor=92400E)
![JavaScript ES6+](https://img.shields.io/badge/JavaScript%20ES6+-0F172A?style=for-the-badge&logo=javascript&logoColor=FBBF24&labelColor=78350F)
![JWT Auth](https://img.shields.io/badge/JWT%20%26%20Bcrypt-0F172A?style=for-the-badge&logo=jsonwebtokens&logoColor=FDE68A&labelColor=B45309)

</div>

<img src="public/readme/gold-divider.svg" width="100%" alt="Gold Divider" />

## 🚀 Quick Start & Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/J-egathis/GoldFlow-Jewellery-Shop-Software.git
cd GoldFlow-Jewellery-Shop-Software
```

### 2️⃣ Install Node Dependencies
```bash
npm install
```

### 3️⃣ Configure & Import Demo Database
Make sure **MySQL Server** is running locally, then choose either option:

- **Option A — Import Full Demo SQL Dump (MySQL Workbench / CLI):**
  ```bash
  mysql -u root -p < demo_database.sql
  ```
- **Option B — Auto-Setup via Node.js Seeder:**
  Create an empty database (`CREATE DATABASE IF NOT EXISTS goldflow;`), copy `.env.example` to `.env` with your MySQL credentials, and run:
  ```bash
  npm run seed
  ```

### 4️⃣ Launch GoldFlow Server
```bash
npm start
```
- 💻 **PC Showroom Terminal:** `http://localhost:3000`
- 📱 **Mobile QR Scanner (Same Wi-Fi LAN):** `http://<YOUR-LOCAL-IP>:3000`

<img src="public/readme/gold-divider.svg" width="100%" alt="Gold Divider" />

## 👨‍💻 Developer Profile

<div align="center">

<a href="https://github.com/J-egathis">
  <img src="public/readme/gold-developer-card.svg" width="100%" alt="Jegathis M - Full Stack Developer And Software Developer" />
</a>

<br><br>

| Field | Details |
| :--- | :--- |
| **👤 Name** | **Jegathis M** |
| **💼 Role** | **Full Stack Developer And Software Developer** |
| **🔗 Profile** | **[J-egathis (Jegathis M)](https://github.com/J-egathis)** |

<br>

[![GitHub Profile](https://img.shields.io/badge/GitHub-J--egathis%20(Jegathis%20M)-F59E0B?style=for-the-badge&logo=github&logoColor=FDE68A&labelColor=0F172A)](https://github.com/J-egathis)
[![Full Stack Developer](https://img.shields.io/badge/Role-Full%20Stack%20%26%20Software%20Developer-D97706?style=for-the-badge&labelColor=0F172A)](https://github.com/J-egathis)
[![Repository](https://img.shields.io/badge/Repo-GoldFlow%20Jewellery%20Software-B45309?style=for-the-badge&logo=git&logoColor=FDE68A&labelColor=0F172A)](https://github.com/J-egathis/GoldFlow-Jewellery-Shop-Software)

</div>

<img src="public/readme/gold-divider.svg" width="100%" alt="Gold Divider" />

## 📜 License

This project is created for **educational, portfolio, and demonstration purposes.**  
© 2026 **Jegathis M** — All Rights Reserved.

---

<div align="center">

### 👑 GOLDFLOW — LUXURY JEWELLERY ERP & POS

**Weigh  •  Scan  •  Bill  •  Approve  •  Manage**

*Transforming Traditional Jewellery Showrooms into Smart Digital Experiences.*

<br>

⭐ **If you like this project, consider giving the repository a Star on GitHub!** ⭐

<br>

<img src="public/readme/gold-footer-anim.svg" width="100%" alt="GoldFlow Animated 24K Gold Wave Footer" />

</div>
