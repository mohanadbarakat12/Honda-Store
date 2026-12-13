<div align="center">
  <img src="./logo-full-electronics.png" alt="Honda Store Logo" width="320" />

  <h3>⚡ Honda Store — Honda استور</h3>
  <p><strong>Bilingual (AR/EN) Full-Stack E-Commerce Progressive Web App (PWA) for Gaming & Electronics in Egypt</strong></p>

  <p>
    <a href="https://honda-store.mohanadbarakat999.workers.dev/">
      <img src="https://img.shields.io/badge/Live%20Demo-Visit%20Store-D90429?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Version-v10.0-111116?style=for-the-badge" alt="Version" />
    <img src="https://img.shields.io/badge/PWA-Installable-FF3B4E?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA" />
    <img src="https://img.shields.io/badge/Firebase-Realtime%20DB-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  </p>
</div>

---

## 📌 Overview | نظرة عامة

**Honda Store (Honda استور)** is a lightweight, zero-framework, high-performance e-commerce web application tailored for the Egyptian market (EGP). Built as a complete **Progressive Web App (PWA)** with a custom **Carbon Black & Crimson Red** gaming hardware theme, it delivers real-time cloud synchronization, automated customer email invoicing, instant Telegram admin alerts, and built-in anti-fraud protection.

**Honda استور** هو متجر إلكتروني متكامل (PWA) مصمم للسوق المصري، يدعم اللغتين العربية والإنجليزية بشكل فوري، مع مزامنة سحابية لحظية عبر Firebase، وإشعارات تلقائية عبر الإيميل وتيليجرام، ولوحة إدارة متكاملة.

---

## ✨ Key Features | أبرز المميزات

| Category | Features |
| :--- | :--- |
| **🌐 Bilingual & RTL/LTR** | Instant Arabic (RTL) and English (LTR) switching with localized pricing (EGP), categories, and UI. |
| **📱 Installable PWA** | Full offline shell caching (`sw.js`), custom app icons (`180px`, `192px`, `512px`, `SVG`), and native standalone install prompt. |
| **☁️ Real-Time Cloud Sync** | Live inventory, pricing, discounts, and order tracking powered by **Firebase Realtime Database** REST API. |
| **🛠️ Admin Dashboard** | Full CRUD for products, automatic discount percentage calculator, KPI revenue/stock analytics, and live order status management. |
| **📧 Automated Notifications** | Instant HTML invoice & status update emails via **EmailJS**, plus real-time order/cancellation alerts via **Telegram Bot API** & WhatsApp links. |
| **🛡️ Security & Anti-Fraud** | Progressive brute-force login lockout (`30s → 1m → 2m → 4m`), account-gated checkout, and a multi-layer customer ban system (Email, Phone & Device ID). |

---

## 🏗️ Tech Stack | التقنيات المستخدمة

* **Frontend:** HTML5, Self-Contained CSS3 (Zero External CDN), Vanilla JavaScript (ES6+)
* **Backend & Database:** Firebase Realtime Database (REST API)
* **Notifications:** EmailJS API, Telegram Bot API, WhatsApp Deep Linking
* **Hosting & Edge Delivery:** Cloudflare Workers / Pages
* **PWA:** Web App Manifest (`manifest.json`) & Custom Service Worker (`sw.js`)

---

## 📂 Project Structure | هيكل المشروع

```text
Honda-Store/
├── index.html                  # Core SPA (Storefront, Cart, Checkout, Orders & Admin Dashboard)
├── manifest.json               # PWA Manifest (Carbon Black & Red Theme)
├── sw.js                       # Service Worker (v10 Cache & Network-First Strategy)
├── favicon.ico                 # Multi-size Browser Favicon
├── icon-electronics.svg        # Vector App Icon
├── icon-electronics-32.png     # 32x32 Browser Icon
├── icon-electronics-180.png    # 180x180 Apple Touch Icon
├── icon-electronics-192.png    # 192x192 PWA Icon
├── icon-electronics-512.png    # 512x512 Maskable PWA Icon
├── logo-full-electronics.png   # Full Brand Wordmark (PNG)
└── logo-full-electronics.svg   # Full Brand Wordmark (SVG) 
