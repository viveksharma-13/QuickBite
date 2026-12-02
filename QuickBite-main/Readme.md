# QuickBite

**Full-stack food delivery platform** with customer-facing React app, admin dashboard, and Express/MongoDB backend with Stripe payments.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20App-00D4AA?style=for-the-badge&logo=vercel)](https://viveksharma.dev)
[![Admin Demo](https://img.shields.io/badge/Admin%20Dashboard-Open-85EA2D?style=for-the-badge&logo=react)](https://viveksharma.dev)
[![API](https://img.shields.io/badge/API-Express-FF6B6B?style=for-the-badge&logo=express)](https://quickbite-api.onrender.com)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/viveksharma-13/QuickBite)

---

## Overview

QuickBite is a complete food ordering system with three components: a customer frontend for browsing and ordering, an admin dashboard for menu/order management, and a REST API backend with JWT authentication and Stripe integration.

### Key Capabilities

- **Customer App** — Browse menu, cart, checkout with Stripe, order history
- **Admin Dashboard** — Product CRUD, order management, status updates
- **Backend API** — Express.js, MongoDB, JWT auth, Stripe webhooks
- **Payments** — Stripe Checkout integration
- **Responsive** — Mobile-first design across all interfaces

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Customer Frontend** | React 18, Vite, React Router, Axios |
| **Admin Dashboard** | React 18, Vite, React Router |
| **Backend** | Express.js, Node.js, MongoDB/Mongoose |
| **Auth** | JWT (jsonwebtoken), bcrypt |
| **Payments** | Stripe |
| **Database** | MongoDB Atlas |
| **Deployment** | Vercel (frontends), Render (backend) |

---

## Architecture

```
┌─────────────────┐     ┌─────────────────┐
│  Customer App   │     │  Admin Dashboard │
│   (Vercel)      │     │   (Vercel)       │
└────────┬────────┘     └────────┬────────┘
         │                       │
         └───────────┬───────────┘
                     ▼
            ┌─────────────────┐
            │  Express API    │
            │   (Render)      │
            └────────┬────────┘
                     │
            ┌────────┴────────┐
            ▼                 ▼
      ┌───────────┐    ┌───────────┐
      │  MongoDB  │    │  Stripe   │
      │  (Atlas)  │    │ (Webhooks)│
      └───────────┘    └───────────┘
```

---

## Quick Start

### Prerequisites

- Node.js 18+
- MongoDB Atlas account (free M0 cluster)
- Stripe account (test mode)
- Git

### 1. Clone & Configure

```bash
git clone https://github.com/viveksharma-13/QuickBite.git
cd QuickBite/QuickBite-main

# Backend
cd Backend
cp .env.example .env
# Edit .env with your values

# Admin
cd ../Admin
cp .env.example .env

# Frontend
cd ../Frontend
cp .env.example .env
```

### 2. Install Dependencies

```bash
# Backend
cd Backend && npm install

# Admin
cd ../Admin && npm install

# Frontend
cd ../Frontend && npm install
```

### 3. Run Locally

```bash
# Terminal 1 - Backend (port 4000)
cd Backend && npm run server

# Terminal 2 - Admin (port 5173)
cd Admin && npm run dev

# Terminal 3 - Frontend (port 5174)
cd Frontend && npm run dev
```

---

## Project Structure

```
QuickBite-main/
├── Backend/                 # Express.js API
│   ├── config/
│   │   └── db.js           # MongoDB connection
│   ├── controllers/         # Route handlers
│   ├── middleware/
│   │   └── auth.js         # JWT verification
│   ├── models/
│   │   ├── foodModel.js
│   │   ├── orderModel.js
│   │   └── userModel.js
│   ├── routes/
│   │   ├── cartRoute.js
│   │   ├── foodRoute.js
│   │   ├── orderRoute.js
│   │   └── userRoute.js
│   ├── server.js           # Entry point
│   ├── package.json
│   └── .env.example
├── Admin/                   # Admin Dashboard (React + Vite)
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── .env.example
├── Frontend/                # Customer App (React + Vite)
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── .env.example
├── Project_Screenshots/     # UI screenshots
└── README.md
```

---

## Environment Variables

### Backend (`.env`)

```env
# MongoDB
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/quickbite

# JWT
JWT_SECRET=your-super-secret-jwt-key-min-32-chars

# Stripe
STRIPE_SECRET_KEY=sk_test_your_stripe_secret
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# Server
PORT=4000
NODE_ENV=development
```

### Admin (`.env`)

```env
VITE_API_URL=http://localhost:4000
```

### Frontend (`.env`)

```env
VITE_API_URL=http://localhost:4000
VITE_STRIPE_PUBLIC_KEY=pk_test_your_stripe_public
```

---

## Deployment

### Backend (Render)

1. Create **Web Service** from repository
2. Root directory: `QuickBite-main/Backend`
3. Build command: `npm install`
4. Start command: `node server.js`
5. Add **MongoDB Atlas** connection string as `MONGODB_URI`
6. Environment variables:
   - `JWT_SECRET` → generate: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`
   - `STRIPE_SECRET_KEY` → from Stripe Dashboard
   - `STRIPE_WEBHOOK_SECRET` → from Stripe CLI (`stripe listen --forward-to localhost:4000/webhook`)

### Admin Dashboard (Vercel)

1. Import repository in Vercel
2. Root directory: `QuickBite-main/Admin`
3. Build command: `npm run build`
4. Output directory: `dist`
5. Environment variables:
   - `VITE_API_URL` = `https://your-api.onrender.com`

### Customer Frontend (Vercel)

1. Import repository in Vercel
2. Root directory: `QuickBite-main/Frontend`
3. Build command: `npm run build`
4. Output directory: `dist`
5. Environment variables:
   - `VITE_API_URL` = `https://your-api.onrender.com`
   - `VITE_STRIPE_PUBLIC_KEY` = from Stripe Dashboard

---

## Demo Mode

Without MongoDB/Stripe credentials:
- Frontend UI fully functional with mock data
- Admin dashboard shows sample products/orders
- API returns mock responses
- Perfect for UI exploration

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/user/register` | User registration |
| POST | `/api/user/login` | User login |
| GET | `/api/food/list` | List all food items |
| POST | `/api/food/add` | Add food (admin) |
| DELETE | `/api/food/remove` | Remove food (admin) |
| POST | `/api/cart/add` | Add to cart |
| GET | `/api/cart/get` | Get cart |
| POST | `/api/order/place` | Place order |
| GET | `/api/order/user` | User orders |
| GET | `/api/order/list` | All orders (admin) |
| PATCH | `/api/order/status` | Update status (admin) |
| POST | `/api/payment/stripe` | Create Stripe session |

---

## Screenshots

### Customer App
| Home | Menu | Cart | Orders | Payment |
|------|------|------|--------|---------|
| ![Home](Project_Screenshots/UserHomePage.png) | ![Menu](Project_Screenshots/Menu.png) | ![Cart](Project_Screenshots/Cart_View.png) | ![Orders](Project_Screenshots/MyOrders.png) | ![Payment](Project_Screenshots/Stripe_Payment.png) |

### Admin Dashboard
| Add Products | List Items | Orders |
|--------------|------------|--------|
| ![Add](Project_Screenshots/Admin_AddProducts.png) | ![List](Project_Screenshots/Admin_ListItems.png) | ![Orders](Project_Screenshots/Admin_OrdersView.png) |

---

## License

MIT License

---

## Author

**Vivek Sharma** — Full Stack Engineer · AI Engineer · Generative AI · AI Automation

- GitHub: [@viveksharma-13](https://github.com/viveksharma-13)
- LinkedIn: [vivek-sharma-ai](https://linkedin.com/in/vivek-sharma-ai)
- Email: vivek.sharma227777@gmail.com