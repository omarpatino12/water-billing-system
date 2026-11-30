# 💧 Water District Billing System

A full web-based billing and operations system for water utilities, covering meter reading, billing, payments, collections, and disconnections. It is built with **Laravel** and **currently in production use** at a municipal water district in the Philippines.

> 🔒 **Source code is private** because this is a client project. This repository is a showcase only.
> Client names and real figures are blurred in the screenshots. **A live demo walkthrough is available on request.**

---

## ✨ Key Features

### 📟 Meter Reading & Billing
- Meter reading entry, with admin adjustment for corrections
- Automatic bill generation from consumption
- Arrears tracking and penalty computation for late payments
- Meter replacement / change history per customer
- Customer grouping by zone or route

### 💵 Payments & Collections
- Cashier payment processing with **partial payment** support
- Other fees and miscellaneous payments
- **Official Receipt (OR) report** for daily collections
- **GCash payment submission**: customers upload proof of payment, and cashiers approve or reject it with live notifications
- **Online payment checkout**: customers look up their account and pay without logging in
- Full transaction history per customer

### 🌐 Customer Portal
- Customers log in to view their bills, payment records, and balances
- Pay online from the portal

### ⚠️ Disconnection Management
- **Automated disconnection** of overdue accounts (scheduled Artisan command + cron job)
- Printable disconnection letters, one at a time or in bulk
- Reconnection processing

### 📱 Offline Field App (PWA)
- Meter readers and collectors can record readings and payments **with no internet**
- Data is stored locally (IndexedDB) and **syncs automatically** once back online

### 📲 SMS Notifications
- SMS alerts to customers through the Semaphore SMS API

### 🛠️ Administration
- Role-based access: **Super Admin, Admin, Cashier, Meter Reader/Plumber, Customer**
- Staff management (activate/deactivate, password reset)
- Expense tracking by category
- **Database backups**: SQL and CSV download, plus automatic backups
- System settings, user profile settings
- **16 color themes** with themed login page
- Software license activation and management

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel (PHP) |
| Database | MySQL |
| Frontend | Blade, JavaScript |
| Auth & Roles | Laravel Auth + role-based permissions |
| Offline | Progressive Web App (Service Worker + IndexedDB) |
| SMS | Semaphore API |
| Hosting | Hostinger (shared hosting, cron jobs, SSH deployment) |

---

## 📸 Screenshots

**Dashboard**: collections, expenses, unpaid accounts, notices, and charts at a glance
![Dashboard](screenshots/dashboard.png)

**Login**
![Login](screenshots/login.png)

**Data Backup**: SQL backup, CSV export, and scheduled auto-backups
![Data Backup](screenshots/backup.png)

**Theme Settings**: switchable color themes
![Theme Settings](screenshots/themes.png)

---

## 👨‍💻 About the Developer

**Omar Patiño**: Full-stack Laravel developer based in Davao del Norte, Philippines.
I build custom business systems for government offices and small businesses, covering billing, POS, records, and management systems, from development to deployment and maintenance.

📩 Open for freelance and remote work. Contact me through GitHub or my freelance profiles.

---

© 2026 Omar Patiño. All rights reserved.
