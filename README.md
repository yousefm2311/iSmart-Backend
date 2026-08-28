<div align="center">
  <!-- Replace with actual project logo -->
  <h1>🌟 iSmart Workspace Backend</h1>

  **An Enterprise-Level Unified Backend API for Real-Time Chat, IT Asset Management, SNMP Printer Monitoring, Helpdesk Ticketing, and Purchasing.**

  [![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
  [![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)](https://expressjs.com/)
  [![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
  [![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
  [![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)
</div>

---

## 📖 Overview

The **iSmart Workspace Backend** is a highly modular, scalable, and feature-rich API built with Node.js and Express. It serves as the core engine for an enterprise workplace ecosystem, seamlessly integrating essential business operations. From real-time team communication and document scanning to advanced IT asset tracking, automated SNMP printer monitoring, and a fully-fledged helpdesk ticketing system, this backend is designed to handle complex organizational workflows efficiently.

---

## ✨ Key Features

* **💬 Real-Time Messenger (Chat):** Full-featured messaging system supporting direct conversations, group chats, departments, branches, and custom roles powered by Socket.io.
* **🖨️ Automated Printer Monitoring:** Utilizes SNMP (`net-snmp`) to actively poll network printers, track toner levels, generate waste statistics, and trigger automated alerts/notifications.
* **💻 IT Asset Management:** Comprehensive tracking of IT assets, control records, operations, attachments, and spare parts inventory.
* **🎫 Helpdesk Ticketing System:** Internal support ticketing with counters, automated updates tracking, and customizable ticket settings.
* **🛒 Purchasing Module:** Manages Purchase Requests (PR) and Purchase Receipts to streamline the procurement cycle.
* **📄 Document Management:** Secure storage, generation, and retrieval of user-owned PDF documents.
* **🛡️ Admin & Security:** Robust RBAC (Role-Based Access Control), JWT authentication, system backups, OTA (Over-The-Air) updates management, and rate-limiting via Redis.
* **📊 Reporting:** Automated generation of Excel (`exceljs`) and PDF (`pdfkit`) reports for various modules.

---

## 🏗 Architecture & Tech Stack

The project follows a **Modular Feature-Based Architecture**, where each core domain (Chat, Printers, IT Assets, Tickets, etc.) is encapsulated within its own directory containing its specific controllers, models, routes, and services. This ensures clean code separation and scalability.

* **Backend Framework**: [Node.js](https://nodejs.org/) with [Express](https://expressjs.com/)
* **Database (NoSQL)**: [MongoDB](https://www.mongodb.com/) (using Mongoose ORM)
* **Caching & Rate Limiting**: [Redis](https://redis.io/) (via `ioredis`)
* **Real-Time Engine**: [Socket.io](https://socket.io/)
* **Authentication**: JWT (`jsonwebtoken`) and bcrypt for password hashing
* **Hardware Protocols**: `net-snmp` for printer communication
* **Push Notifications**: Firebase Admin SDK (`firebase-admin`)
* **Task Scheduling**: `node-cron` for automated tasks like SNMP polling and database backups

### 📂 Directory Structure

```text
src/
├── admin/              # Admin dashboard, backups, OTA updates, and announcements
├── chat/               # Real-time messenger, roles, branches, departments, audit logs
├── config/             # Database, Redis, and global system configurations
├── controllers/        # Core controllers (Auth, Users, Documents)
├── it-assets/          # IT Asset tracking, spare parts, and control records
├── middleware/         # Security (Helmet), Auth validation, Error handling, Rate limiting
├── models/             # Core Mongoose models (User, Document, Push Devices)
├── printers/           # SNMP integration, toner stats, sync logs, branch associations
├── purchasing/         # Purchase requests (PR), receipts, and counters
├── routes/             # Core API route definitions
├── scripts/            # Database seeding and maintenance scripts
├── services/           # Reusable business logic and external service integrations
├── tickets/            # Helpdesk tickets, updates, and configurations
├── utils/              # Helpers (Storage, file uploads via Multer, PDF/Excel gen)
└── server.js           # Application entry point
```

---

## 🚀 Getting Started

### Prerequisites
* **Node.js**: v18.0.0 or higher
* **MongoDB**: Running instance (Local or Atlas)
* **Redis**: Running instance (Local or Cloud)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd iSmart-Messenger-Full/iSmart\ Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment Variables**
   Copy the example environment file and update it with your credentials:
   ```bash
   cp .env.example .env
   ```
   *Make sure to configure `MONGODB_URI`, `REDIS_URL`, and `JWT_SECRET`.*

4. **Seed the Database (Optional but Recommended)**
   To create default administrative users and demo accounts:
   ```bash
   npm run seed
   ```
   *Demo accounts (Check `.env.example` for bootstrap admin credentials):*
   * `admin@example.com`
   * `backup-admin@example.com`

5. **Run the Server**
   
   *For Development (with auto-reload):*
   ```bash
   npm run dev
   ```
   
   *For Production:*
   ```bash
   npm start
   ```

---

## 🔒 Security & Performance

* **Rate Limiting:** IP-based rate limiting powered by Redis (`rate-limit-redis`) to prevent brute-force attacks.
* **Data Sanitization:** Strict request validation using `express-validator`.
* **Headers Protection:** Configured with `helmet` to secure Express HTTP headers.
* **Storage Optimization:** File uploads are chunked and streamed via `multer` with support for compressed archives (`archiver`/`unzipper`).

---

## 📄 License
This project is proprietary and confidential. Unauthorized copying, distribution, or modification is strictly prohibited.
