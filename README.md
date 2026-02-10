# 🛒 BazaarHub — India Ka Apna Online Bazaar

A fully functional **e-commerce web app** built with React + Vite.  
Live shopping experience with cart, orders, login, admin panel and more — sab kuch ek jagah!

---

## 🚀 Features

- 🏠 **Homepage** — Hero banner, category filter, product grid
- 🛍️ **Product Pages** — Details, quantity selector, wishlist, related products
- 🛒 **Cart** — Add/remove items, quantity update, order summary
- 💳 **Checkout** — Address form, payment method selection
- 🔐 **Auth** — Login & Signup with demo accounts
- 👤 **Profile** — Order history, account info
- ⚙️ **Admin Panel** — Dashboard stats, manage products (add/edit/delete), view orders & users
- 📦 **Orders Page** — Track placed orders
- ❤️ **Wishlist** — Save favourite products
- 🔔 **Toast Notifications** — Smooth feedback on every action
- 📱 **Responsive Design** — Works on mobile & desktop

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| ⚛️ React 18 | UI Library |
| ⚡ Vite 5 | Build Tool |
| 🎨 CSS-in-JS | Styling (inline `<style>` tag) |
| 🔤 Sora Font | Typography (Google Fonts) |

---

## 📦 Installation & Run Kaise Karein

```bash
# 1. Repository clone karein
git clone https://github.com/YOUR_USERNAME/bazaarhub.git

# 2. Folder mein jaayein
cd bazaarhub

# 3. Dependencies install karein
npm install

# 4. Development server start karein
npm run dev
```

Browser mein open karein: **http://localhost:5173**

---

## 🏗️ Build for Production

```bash
npm run build
```

Build files `dist/` folder mein generate honge.

---

## 👤 Demo Accounts

| Role | Email | Password |
|---|---|---|
| 🔑 Admin | admin@shop.com | admin123 |
| 👤 User | rahul@gmail.com | pass123 |

> Admin account se **Admin Panel** access kar sakte hain — products add/edit/delete, orders dekhna, users dekhna.

---

## 📁 Project Structure

```
bazaarhub-vite/
├── index.html          # Entry HTML file
├── vite.config.js      # Vite configuration
├── package.json        # Dependencies
└── src/
    ├── main.jsx        # React app entry point
    └── App.jsx         # Main app (all components)
```

---

## 📸 Pages Overview

| Page | Description |
|---|---|
| `/` Home | Product listing with search & filters |
| Product Detail | Full info, add to cart, wishlist |
| Cart | Items, pricing, checkout button |
| Checkout | Address + payment form |
| Login / Signup | Authentication pages |
| Profile | User info + order history |
| Admin Panel | Full store management |
| Orders | Order tracking |

---

## 🌐 Deploy on Vercel (Free)

```bash
# 1. Build karein
npm run build

# 2. Vercel CLI se deploy karein
npx vercel --prod
```

Ya seedha **vercel.com** par GitHub repo connect karke auto-deploy karein.

---

## 📄 License

MIT License — Free to use and modify.

---

<div align="center">
  Made with ❤️ in India &nbsp;|&nbsp; BazaarHub 2025
</div>
