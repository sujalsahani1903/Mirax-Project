# DreamHealth Foods | Full-Stack E-Commerce Platform


---

##  Project Overview

This application manages the entire customer journey—from secure user authentication and product discovery to a seamless checkout process. It also includes a comprehensive **Admin Suite** for inventory management and sales analytics.

### 👤 User Features
- **Secure Authentication:** JWT-based signup and login with password hashing.
- **Dynamic Catalog:** Browse premium health products (Diabetic Atta, Multigrain, etc.).
- **Cart Management:** Real-time state-managed shopping cart with persistent data.
- **Secure Checkout:** Integrated payment gateway (Razorpay/Stripe) in test mode.
- **Order History:** Personalized dashboard to track previous purchases and statuses.

### 🛠️ Admin Features
- **Inventory Control:** Full CRUD functionality (Create, Read, Update, Delete) for products.
- **User Management:** Monitor registered customers and their activity.
- **Order Fulfillment:** View and manage incoming orders in real-time.
- **Analytics Dashboard:** Visual representation of sales trends and popular product categories.

---

## 🧑‍💻 Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | **React.js** | Declarative UI and Component-based architecture |
| **Styling** | ** CSS** | Utility-first responsive design |
| **Backend** | **Flask (Python)** | Lightweight RESTful API development |
| **Auth** | **Flask-JWT-Extended** | Stateless authentication via JSON Web Tokens |
| **Database** | **MySQL** | Structured relational data storage |
| **Payments** | **Razorpay/Stripe API**| Secure transaction orchestration |

---

## 📂 Project Structure

```text
├── backend/                # Flask REST API
│   ├── app/                # Application logic & Blueprints
│   ├── models.py           # MySQL Database Schemas
│   ├── routes/             # API Endpoints (Auth, Products, Orders)
│   └── requirements.txt    # Python Dependencies
└── frontend/               # React SPA
    ├── src/
    │   ├── components/     # Reusable UI (Navbar, ProductCard)
    │   ├── context/        # Auth & Cart Global State
    │   ├── pages/          # Home, Admin Dashboard, Checkout
    │   └── services/       # Axios API Interceptors
    └── package.json        # Frontend Dependencies
