<div align="center">
  <h1><img src="image_Y0Y5Z9.png" width="20" height="20" alt="GoCart Favicon"> Westongate technologies</h1>
  <p>
    An open-source multi-vendor e-commerce platform built with the MERN Stack (MongoDB, Express, React, Node.js), Vite, and Tailwind CSS.
  </p>
  <p>
    <a href="https://github.com"><img src="image_wf-6av.png" alt="License"></a>
    <a href="https://github.com"><img src="image_YH1Nyx.png" alt="PRs Welcome"></a>
    <a href="https://github.com"><img src="image_s5w0Lf.png" alt="GitHub issues"></a>
  </p>
</div>

---

## 📖 Table of Contents
- [✨ Features](#-features)
- [🛠️ Tech Stack](#-tech-stack)
- [🚀 Project Architecture](#-project-architecture)
- [💻 Getting Started](#-getting-started)
- [📡 API Endpoints](#-api-endpoints)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)

---

## ✨ Features
- **Multi-Vendor System:** Allows distinct permissions for buyers, platform admins, and storefront sellers.
- **Unified SPA Experience:** Client-side fallback handling for a Single Page Application (SPA).
- **Hybrid Storage Backends:** Dynamic database connectivity preferring high-performance serverless structures with stable storage fallbacks.
- **Rate-Limited Security:** Dedicated pipeline locks to safeguard auth processes and public client feedback.

---

## 🛠️ Tech Stack
- **Frontend:** React (Vite compilation layer), Tailwind CSS
- **Backend Infrastructure:** Node.js (ES Modules syntax), Express, Multer storage engines
- **Primary Persistence:** MongoDB Atlas (Mongoose ODM layer)
- **Asynchronous Workflows:** Inngest event execution layers
- **Cloud Assets CDN:** Cloudinary image asset optimization pipelines

---

## 🚀 Project Architecture

The workspace isolates frontend views and backend logic to provide a clean decoupling layer:

```filepath
├── client/              # React SPA source files (Vite configuration)
│   └── dist/            # Compiled static single-page web bundle
└── server/              # Node.js server engine (Express configurations)
    ├── config/          # Environment setups & DB layer engines
    ├── controllers/     # Route business-logic handlers
    ├── routes/          # Isolated structural Express API paths
    └── server.js        # Main entry script for structural initialization
```

---

## 💻 Getting Started

### 1. Prerequisites
Ensure you have **Node.js** installed on your workstation.

### 2. Environment Variables Configuration
Create a `.env` file in your root workspace. Configure your credentials matching the following structural parameters:

```env
NODE_ENV=production
PORT=4000

# API Gateways & CORS Rules
SITE_URL=https://your-domain.com
ALLOWED_ORIGINS=https://your-domain.com

# Cryptographic Keys
JWT_SECRET=replace_with_a_long_random_secret_string

# Default Administrator Settings
ADMIN_EMAIL=admin@your-domain.com
ADMIN_PASSWORD=replace_with_strong_password


# Email Dispatch Configurations
SMTP_HOST=://gmail.com
SMTP_PORT=465
SMTP_USER=your_sender_address
SMTP_PASS=your_app_password
```

### 3. Installation & Local Development

Install dependencies for the respective project scope:

```bash
# Set up backend packages
npm install

# Initialize development hot-reloads via nodemon
npm run dev
```

---

## 📡 API Endpoints

The core backend exposes system operations structured below under the `/api` routing scope:

| Mount Domain | HTTP Protocol | Resource Path | Authentication Tier | Request Schema Type |
| :--- | :--- | :--- | :--- | :--- |
| **Authentication** | `POST` | `/api/auth/register` | Public Access | `application/json` |
| | `POST` | `/api/auth/login` | Rate Limited (Brute Shield) | `application/json` |
| | `GET` | `/api/auth/me` | Logged-in User | Token Bearer |
| | `PUT` | `/api/auth/admin-credentials` | Admin Role Restricted | Token Bearer |
| **Inventory** | `POST` | `/api/product/add` | Seller Scope Guarded | `multipart/form-data` |
| | `GET` | `/api/product/list` | Public Access | URL Query Params |
| **Orders** | `POST` | `/api/order/place` | Optional Auth (Guest Allowed) | `multipart/form-data` |
| | `GET` | `/api/order/user-orders` | Verified Customer Account | Token Bearer |
| | `POST` | `/api/order/status` | Seller Scope Guarded | `application/json` |
| **Inquiries** | `POST` | `/api/contact/submit` | Rate Limited Form | `application/json` |
| **Diagnostics** | `GET` | `/api/health` | Public Monitor | Health Status Ping |

---

## 🤝 Contributing
We welcome contributions! Please review our [CONTRIBUTING.md](./CONTRIBUTING.md) for detailed guidelines on code styles and pull request procedures, and confirm that all text interactions mirror our [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

---

## 📜 License
This project is open-source, managed under the terms of the MIT License. See the [LICENSE.md](./LICENSE.md) file for extensive layout clauses.
