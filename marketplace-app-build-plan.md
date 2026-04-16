# Marketplace App — Complete Build Plan
> Cross-platform e-commerce marketplace for Android, iOS, and Web  
> Built entirely with free tools using AI agents — zero coding required from you

---

## Table of Contents

1. [Overview & Goals](#1-overview--goals)
2. [Tech Stack — Free Tools Only](#2-tech-stack--free-tools-only)
3. [System Architecture](#3-system-architecture)
4. [Complete API Reference](#4-complete-api-reference)
5. [Plan A — Database](#5-plan-a--database)
6. [Plan B — Backend](#6-plan-b--backend)
7. [Plan C — Frontend Web](#7-plan-c--frontend-web)
8. [Plan D — Mobile App](#8-plan-d--mobile-app)
9. [Plan E — Deployment](#9-plan-e--deployment)
10. [Agent Prompt Templates](#10-agent-prompt-templates)
11. [Execution Order & Timeline](#11-execution-order--timeline)
12. [Free Account Setup Checklist](#12-free-account-setup-checklist)

---

## 1. Overview & Goals

### What you are building
A full-featured e-commerce marketplace where:
- **Sellers** can register, list products with images, manage listings, and receive orders
- **Buyers** can browse, search, filter, add to cart, checkout, and track orders
- The app runs on **Android**, **iOS**, and **Web (PC + mobile browser)**

### Your role
You are the **Product Director**. You describe features in plain English. AI agents write all the code. You review, test, and approve.

### Core principle
> Every task in this plan is written as a prompt you give to an AI agent. You never write code yourself.

---

## 2. Tech Stack — Free Tools Only

| Layer | Tool | Cost |
|---|---|---|
| Planning & prompts | Claude (claude.ai) | Free |
| Initial app generation | Bolt.new | Free tier |
| Code writing & editing | Claude Code | Free tier |
| Code editor | VS Code | Free forever |
| Version control | GitHub | Free forever |
| Database | Supabase (PostgreSQL) | Free — 500 MB |
| Image storage | Cloudinary | Free — 25 GB |
| Email sending | Resend | Free — 3,000/month |
| Payments (dev/test) | Stripe test mode | Free — no real charges |
| Push notifications | Expo Notifications | Free |
| Web hosting | Vercel | Free forever |
| Backend hosting | Render | Free tier |
| Mobile development | Expo + Expo Go | Free |
| Mobile builds | EAS Build | Free — 30 builds/month |

**Total cost before going live: ₹0**

---

## 3. System Architecture

```
┌─────────────────────────────────────────────────────┐
│                  CLIENT LAYER                        │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ │
│  │  Web App     │ │ Android App  │ │   iOS App    │ │
│  │  React.js    │ │ React Native │ │ React Native │ │
│  │  Vercel      │ │ Expo         │ │ Expo         │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ │
└─────────────────────────┬───────────────────────────┘
                          │ HTTPS / REST API
┌─────────────────────────▼───────────────────────────┐
│               API GATEWAY                            │
│         Node.js + Express on Render                  │
│    Auth Middleware · Rate Limiting · Routing         │
└─────────────────────────┬───────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────┐
│              BACKEND MODULES                         │
│  ┌──────┐ ┌──────┐ ┌──────────┐ ┌──────┐           │
│  │ Auth │ │Users │ │ Products │ │Orders│           │
│  └──────┘ └──────┘ └──────────┘ └──────┘           │
│  ┌──────────┐ ┌─────────┐ ┌───────┐ ┌─────────────┐│
│  │ Payments │ │ Reviews │ │ Media │ │Notifications││
│  └──────────┘ └─────────┘ └───────┘ └─────────────┘│
└─────────────────────────┬───────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────┐
│              DATA LAYER — Supabase                   │
│  users · products · orders · reviews · payments      │
│  cart_items · addresses · notifications · categories │
└─────────────────────────┬───────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────┐
│           THIRD-PARTY SERVICES                       │
│  Stripe · Cloudinary · Resend · Expo Notifications  │
└─────────────────────────────────────────────────────┘
```

### Module → Responsibility map

| Module | Responsibility |
|---|---|
| Auth | Register, login, JWT tokens, password reset |
| Users | Profiles, saved addresses, account settings |
| Products | Create/edit/delete listings, search, filter, categories |
| Orders | Cart management, order placement, status tracking |
| Payments | Stripe integration, refunds, payment history |
| Reviews | Product ratings, buyer reviews, seller ratings |
| Media | Image upload to Cloudinary, URL management |
| Notifications | Email alerts, push notifications, in-app alerts |

---

## 4. Complete API Reference

### 4.1 Auth APIs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | None | Create buyer or seller account |
| POST | `/api/auth/login` | None | Login, returns JWT + refresh token |
| POST | `/api/auth/logout` | JWT | Invalidate session |
| POST | `/api/auth/refresh-token` | Refresh token | Get new JWT |
| POST | `/api/auth/forgot-password` | None | Send reset email |
| POST | `/api/auth/reset-password` | Reset token | Set new password |
| GET | `/api/auth/me` | JWT | Get current user info |

### 4.2 Users APIs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/users/:id` | None | Get public user/seller profile |
| PUT | `/api/users/:id` | JWT (own) | Update name, bio, avatar |
| GET | `/api/users/:id/addresses` | JWT (own) | List saved addresses |
| POST | `/api/users/:id/addresses` | JWT (own) | Add new address |
| PUT | `/api/users/:id/addresses/:addrId` | JWT (own) | Update address |
| DELETE | `/api/users/:id/addresses/:addrId` | JWT (own) | Delete address |

### 4.3 Products APIs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/products` | None | List all products (paginated, 20/page) |
| GET | `/api/products/search?q=` | None | Full-text search |
| GET | `/api/products/categories` | None | List all categories |
| GET | `/api/products?category=&minPrice=&maxPrice=&sort=` | None | Filter + sort products |
| GET | `/api/products/:id` | None | Single product detail |
| POST | `/api/products` | JWT (seller) | Create new listing |
| PUT | `/api/products/:id` | JWT (owner) | Update listing |
| DELETE | `/api/products/:id` | JWT (owner) | Delete listing |
| GET | `/api/sellers/:id/products` | None | All products by a seller |

### 4.4 Orders APIs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/cart` | JWT | Get current cart |
| POST | `/api/cart/items` | JWT | Add item to cart |
| PUT | `/api/cart/items/:itemId` | JWT | Update item quantity |
| DELETE | `/api/cart/items/:itemId` | JWT | Remove item from cart |
| DELETE | `/api/cart` | JWT | Clear entire cart |
| POST | `/api/orders` | JWT (buyer) | Place order + create Stripe payment intent |
| GET | `/api/orders` | JWT (buyer) | Buyer's order history |
| GET | `/api/orders/:id` | JWT (own) | Single order detail |
| PUT | `/api/orders/:id/status` | JWT (seller) | Update order status |
| GET | `/api/seller/orders` | JWT (seller) | All orders received by seller |

### 4.5 Payments APIs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/payments/intent` | JWT | Create Stripe payment intent |
| POST | `/api/payments/confirm` | JWT | Confirm payment after Stripe |
| POST | `/api/payments/webhook` | Stripe signature | Update order on payment success |
| GET | `/api/payments/history` | JWT | Buyer payment history |
| POST | `/api/payments/refund` | JWT (buyer) | Request order refund |

### 4.6 Reviews APIs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/products/:id/reviews` | None | Get all reviews + average rating |
| POST | `/api/products/:id/reviews` | JWT (buyer who ordered) | Submit review |
| PUT | `/api/reviews/:id` | JWT (own) | Edit own review |
| DELETE | `/api/reviews/:id` | JWT (own) | Delete own review |
| GET | `/api/sellers/:id/reviews` | None | Seller's aggregate rating |

### 4.7 Media APIs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/media/upload` | JWT | Upload image → Cloudinary, return URL |
| DELETE | `/api/media/:publicId` | JWT (owner) | Delete image from Cloudinary |

### 4.8 Notifications APIs

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/api/notifications` | JWT | Get user's notifications |
| PUT | `/api/notifications/:id/read` | JWT | Mark single notification as read |
| PUT | `/api/notifications/read-all` | JWT | Mark all notifications as read |

---

## 5. Plan A — Database

**Tool:** Supabase (free)  
**Time estimate:** 1–2 days  
**Prerequisite:** Supabase account created

### Step A1 — Create Supabase project
1. Go to [supabase.com](https://supabase.com)
2. Click **New project**
3. Name it `marketplace`
4. Choose a strong database password and save it
5. Select the region closest to India (Southeast Asia)
6. Wait ~2 minutes for project to provision

### Step A2 — Get your credentials
From your Supabase dashboard → Settings → API:
- Copy `Project URL` → save as `SUPABASE_URL`
- Copy `anon public` key → save as `SUPABASE_ANON_KEY`
- Copy `service_role` key → save as `SUPABASE_SERVICE_ROLE_KEY`
- From Settings → Database: copy `Connection string` → save as `DATABASE_URL`

### Step A3 — Create the schema

Go to **SQL Editor** in Supabase and run the following prompt with Claude to generate the SQL:

> *"Generate complete PostgreSQL SQL to create these tables for a marketplace app: users (with role buyer/seller), addresses, categories, products, product_images, cart_items, orders, order_items, reviews, notifications, payments. Include all foreign keys, indexes on frequently queried columns, and timestamps. Add a trigger to auto-update updated_at fields."*

Paste the generated SQL into Supabase SQL Editor and click **Run**.

### Step A4 — Seed initial data

Ask Claude:
> *"Generate SQL INSERT statements to seed 8 product categories (Electronics, Clothing, Books, Home & Garden, Sports, Toys, Food, Beauty) and one test seller and buyer account for my marketplace."*

Run the seed SQL in Supabase SQL Editor.

### Step A5 — Enable Row Level Security

Ask Claude Code:
> *"Write Supabase RLS policies for my marketplace: users can only edit their own profile, sellers can only edit their own products, buyers can only see their own cart and orders, anyone can read products and reviews."*

Run the generated policy SQL in Supabase SQL Editor.

### Step A6 — Verify

In Supabase → Table Editor, confirm all 11 tables are visible and the seed data is present.

### Database tables summary

| Table | Key columns |
|---|---|
| `users` | id, email, password_hash, role, name, avatar_url, bio |
| `addresses` | id, user_id, street, city, state, pincode, is_default |
| `categories` | id, name, slug, icon_url |
| `products` | id, seller_id, title, description, price, stock, category_id, status |
| `product_images` | id, product_id, url, is_primary |
| `cart_items` | id, buyer_id, product_id, quantity |
| `orders` | id, buyer_id, total_amount, status, stripe_payment_id |
| `order_items` | id, order_id, product_id, quantity, price_at_purchase |
| `reviews` | id, product_id, buyer_id, rating, comment |
| `notifications` | id, user_id, type, message, is_read |
| `payments` | id, order_id, stripe_charge_id, amount, status |

---

## 6. Plan B — Backend

**Tool:** Claude Code + VS Code + GitHub + Render  
**Time estimate:** 3–4 weeks  
**Prerequisite:** Plan A (database) complete, all accounts set up

### Step B1 — Project setup

Install Claude Code:
```bash
npm install -g @anthropic/claude-code
```

Then tell Claude Code:
> *"Create a new Node.js project called `marketplace-backend`. Set up Express with these packages: dotenv, cors, helmet, morgan, express-validator, bcryptjs, jsonwebtoken, pg (postgres), multer, cloudinary, stripe, nodemailer, express-rate-limit. Create this folder structure: `/src/routes`, `/src/controllers`, `/src/middleware`, `/src/models`, `/src/services`, `/src/utils`. Add a `src/index.js` entry point that loads all routes."*

### Step B2 — Environment variables

Create `.env` file with:
```
PORT=5000
DATABASE_URL=your_supabase_connection_string
JWT_SECRET=your_random_long_secret
JWT_REFRESH_SECRET=another_random_secret
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
RESEND_API_KEY=re_...
CLIENT_URL=http://localhost:3000
```

### Step B3 — Auth module

Tell Claude Code:
> *"Build the complete Auth module for my marketplace backend. Include: POST /api/auth/register (accepts name, email, password, role), POST /api/auth/login (returns JWT access token + refresh token), POST /api/auth/logout, POST /api/auth/refresh-token, POST /api/auth/forgot-password (sends email via Resend), POST /api/auth/reset-password, GET /api/auth/me. Use bcryptjs to hash passwords. Store tokens in PostgreSQL. Validate all inputs."*

### Step B4 — Auth middleware

Tell Claude Code:
> *"Create authentication middleware that: (1) reads Bearer token from Authorization header, (2) verifies JWT, (3) attaches user to req.user, (4) returns 401 if invalid. Create a second middleware `requireRole('seller')` that returns 403 if user is not a seller."*

### Step B5 — Users module

Tell Claude Code:
> *"Build the Users module: GET /api/users/:id (public profile), PUT /api/users/:id (update name, bio, avatar — own user only), GET /api/users/:id/addresses, POST /api/users/:id/addresses, PUT /api/users/:id/addresses/:addrId, DELETE /api/users/:id/addresses/:addrId."*

### Step B6 — Products module

Tell Claude Code:
> *"Build the Products module with full CRUD. GET /api/products supports query params: q (search title/description), category, minPrice, maxPrice, sort (newest/price_asc/price_desc), page (default 1), limit (default 20). POST/PUT/DELETE require seller JWT and ownership check. Include GET /api/products/categories and GET /api/sellers/:id/products."*

### Step B7 — Media module

Tell Claude Code:
> *"Build a media upload endpoint POST /api/media/upload. Use multer to accept image files up to 5MB. Upload to Cloudinary using the cloudinary SDK. Return the secure_url and public_id. Add DELETE /api/media/:publicId to remove images. Require JWT auth on both endpoints."*

### Step B8 — Cart module

Tell Claude Code:
> *"Build cart endpoints: GET /api/cart (fetch current user's cart with product details joined), POST /api/cart/items (add product, check stock availability), PUT /api/cart/items/:itemId (update quantity, validate against stock), DELETE /api/cart/items/:itemId, DELETE /api/cart (clear all items). All require buyer JWT."*

### Step B9 — Orders module

Tell Claude Code:
> *"Build the Orders module: POST /api/orders — read buyer's cart, calculate total, create order + order_items rows, create Stripe payment intent, return client_secret to frontend. GET /api/orders — buyer's order history. GET /api/orders/:id — order detail with items. PUT /api/orders/:id/status (seller only) — updates status to: confirmed, shipped, delivered, cancelled. GET /api/seller/orders — all orders received by the logged-in seller."*

### Step B10 — Payments module

Tell Claude Code:
> *"Build Stripe payment integration: POST /api/payments/intent creates a payment intent. POST /api/payments/webhook — verify Stripe webhook signature, handle payment_intent.succeeded event (update order status to 'paid', send confirmation email via Resend, create notification for seller), handle payment_intent.payment_failed (update order to 'failed'). GET /api/payments/history. POST /api/payments/refund — create Stripe refund and update order status."*

### Step B11 — Reviews module

Tell Claude Code:
> *"Build the Reviews module: GET /api/products/:id/reviews returns all reviews with average rating. POST /api/products/:id/reviews — only buyers who have a completed order for that product can review, one review per buyer per product. PUT /api/reviews/:id and DELETE /api/reviews/:id for own reviews. GET /api/sellers/:id/reviews returns aggregated seller rating."*

### Step B12 — Notifications module

Tell Claude Code:
> *"Build notifications: GET /api/notifications (paginated, newest first), PUT /api/notifications/:id/read, PUT /api/notifications/read-all. Create a notification service that: (1) on order placed — notifies seller via email + creates DB notification, (2) on order status change — notifies buyer, (3) on review posted — notifies seller. Use Resend for emails."*

### Step B13 — Error handling & validation

Tell Claude Code:
> *"Add global error handling middleware to my Express app. All errors should return JSON: `{ success: false, message: '...', errors: [] }`. Add express-rate-limit: 100 requests per 15 minutes per IP on all routes, 5 requests per 15 minutes on auth routes. Add helmet and cors with CLIENT_URL whitelist."*

### Step B14 — Push to GitHub

Tell Claude Code:
> *"Initialize a git repository in this project. Create a .gitignore that excludes node_modules, .env, uploads/. Commit all files with message 'Initial backend setup'. Create a GitHub repo called marketplace-backend and push."*

---

## 7. Plan C — Frontend Web

**Tool:** Bolt.new for generation + Claude Code for refinement + Vercel for deploy  
**Time estimate:** 2–3 weeks  
**Prerequisite:** Plan B backend running locally

### Step C1 — Generate base app with Bolt.new

Go to [bolt.new](https://bolt.new) and paste this prompt:

> *"Build a full-stack e-commerce marketplace web app using React.js with React Router v6, Tailwind CSS, and Axios. The app has two user roles: buyer and seller. Include these pages: Homepage with product grid and search bar, Product listing page with category filters and price range filter, Product detail page with image gallery and Add to Cart, Cart page, Checkout page, Login and Register pages with role selection, Seller dashboard with revenue and orders summary, Seller listings management page (add/edit/delete products), Buyer order history page, and User profile page. Use a clean modern design. Connect to a REST API backend at REACT_APP_API_URL env variable."*

Download the project ZIP → extract to a folder → open in VS Code.

### Step C2 — Connect API layer

Tell Claude Code:
> *"In my React app, create a `/src/api` folder with these files: auth.js, products.js, cart.js, orders.js, payments.js, reviews.js, media.js, notifications.js, users.js. Each file exports async functions that call the backend using Axios. Create an Axios instance in `/src/api/axios.js` that: reads base URL from process.env.REACT_APP_API_URL, attaches JWT token from localStorage to every request Authorization header, refreshes token automatically on 401 responses."*

### Step C3 — Auth state management

Tell Claude Code:
> *"Create an AuthContext in `/src/context/AuthContext.js` that stores: user object, isAuthenticated boolean, login function (stores token + user in localStorage), logout function (clears localStorage), role-check helpers isbuyer() and isSeller(). Wrap the entire app in AuthProvider in index.js."*

### Step C4 — Cart state management

Tell Claude Code:
> *"Create a CartContext in `/src/context/CartContext.js` that stores cart items array, total item count for the nav badge, addToCart, removeFromCart, updateQuantity, clearCart functions that call the cart API endpoints. Show optimistic UI updates."*

### Step C5 — Protected routes

Tell Claude Code:
> *"Create a PrivateRoute component that redirects to /login if user is not authenticated. Create a SellerRoute component that redirects to / if user is not a seller. Wrap all buyer-only and seller-only pages with the appropriate route component in App.js."*

### Step C6 — All pages to build

Tell Claude Code one page at a time:

**Homepage:**
> *"Build the Homepage component: hero section with search bar, horizontal scrollable category pills (fetch from /api/products/categories), featured products grid (fetch from /api/products?sort=newest&limit=8), each product card shows image, title, price, seller name, star rating."*

**Product listing page:**
> *"Build the Products page with: search bar (updates URL query param), category filter sidebar, price range slider (min/max inputs), sort dropdown (newest, price low-high, price high-low), responsive product grid, pagination controls. All filters update the API call and URL."*

**Product detail page:**
> *"Build the Product Detail page: image gallery with thumbnail switcher, product title, price, stock count, seller info card with rating (links to seller profile), quantity selector, Add to Cart button (disabled if out of stock), Reviews section showing all reviews with star ratings and average, Add Review form (visible only to buyers who ordered this product)."*

**Cart page:**
> *"Build the Cart page: list of cart items with image, name, price, quantity stepper, remove button, order subtotal, estimated shipping (free over ₹500), total, Proceed to Checkout button."*

**Checkout page:**
> *"Build the Checkout page: saved addresses list with radio select, Add New Address form, order summary sidebar, Stripe Elements card input for payment, Place Order button that calls POST /api/orders then confirms payment with Stripe."*

**Order history page:**
> *"Build the Order History page: list of orders with order ID, date, total, status badge (pending/confirmed/shipped/delivered), View Details link."*

**Order detail page:**
> *"Build the Order Detail page: order items with images, quantities, prices, delivery address, payment info, order status timeline, seller contact info."*

**Seller dashboard:**
> *"Build the Seller Dashboard: top stats cards (total revenue, total orders, active listings, pending orders), recent orders table (last 10), quick actions (Add Product, View All Orders)."*

**Seller listings page:**
> *"Build My Listings page: table of seller's products with image thumbnail, title, price, stock, status toggle (active/inactive), Edit and Delete action buttons, Add New Product button at top."*

**Add/Edit product page:**
> *"Build the Add Product form: title input, description textarea, price input, stock input, category dropdown, image upload section (drag-drop or click, preview images, upload to /api/media/upload, show returned URLs). Edit Product page pre-fills all fields."*

**Profile page:**
> *"Build the Profile page: avatar upload, name, email (read-only), bio, saved addresses list with add/edit/delete, change password section."*

### Step C7 — Navigation

Tell Claude Code:
> *"Build a responsive Navbar: logo on left, search bar in center, cart icon with item count badge, notifications bell with unread count, user avatar dropdown (Profile, My Orders / Dashboard, Logout). On mobile, collapse to hamburger menu. Show different nav items for buyer vs seller."*

### Step C8 — Push to GitHub

Tell Claude Code:
> *"Create a GitHub repo called marketplace-web and push this React project. Create a .gitignore excluding node_modules and .env."*

---

## 8. Plan D — Mobile App

**Tool:** Claude Code + Expo + Expo Go for testing  
**Time estimate:** 2–3 weeks  
**Prerequisite:** Plan C (web app) working

### Step D1 — Initialize Expo project

Tell Claude Code:
> *"Create a new Expo project with TypeScript template: `npx create-expo-app marketplace-mobile --template`. Install these packages: expo-router, axios, expo-secure-store, expo-image-picker, expo-notifications, @stripe/stripe-react-native, react-native-reanimated. Set up the app.json with name 'Marketplace', slug 'marketplace', correct iOS bundle identifier and Android package name."*

### Step D2 — Shared API layer

Tell Claude Code:
> *"Copy the API service files from the web app into `/src/api/` in the mobile project. Replace localStorage with expo-secure-store for JWT token storage. The API base URL should come from a constants file. All functions remain identical to the web app."*

### Step D3 — Navigation structure

Tell Claude Code:
> *"Set up Expo Router with this structure: Tab navigator at bottom with 5 tabs: Home, Search, Cart (with badge), Orders, Profile. Within Home tab: stack for Home → Product Detail → Seller Profile. Within Search tab: stack for Search → Product Detail. Within Orders tab: stack for Orders → Order Detail. Add a separate Auth stack for Login and Register screens."*

### Step D4 — Screens to build

Tell Claude Code one screen at a time:

**Home screen:**
> *"Build the Home screen: search bar at top that navigates to Search tab, horizontal category scroll, featured products in a 2-column FlatList grid. Each product card shows image (using expo-image), title, price, rating. Tapping navigates to Product Detail."*

**Search screen:**
> *"Build the Search screen: text input auto-focused, search results as FlatList, filter bottom sheet (category, price range, sort), empty state when no results."*

**Product detail screen:**
> *"Build the Product Detail screen: ScrollView with image carousel at top (swipeable), title, price, stock, seller info, quantity stepper, Add to Cart button (calls API + shows success toast), Reviews section."*

**Cart screen:**
> *"Build the Cart screen: FlatList of cart items with swipe-to-delete gesture, quantity steppers, subtotal, Checkout button."*

**Checkout screen:**
> *"Build the Checkout screen: saved addresses picker, order summary, Stripe React Native payment sheet integration, Place Order button."*

**Orders screen:**
> *"Build the Orders screen: FlatList of orders with pull-to-refresh, status badges, tap to navigate to Order Detail."*

**Order detail screen:**
> *"Build the Order Detail screen: order items list, delivery address, payment info, order status progress bar (pending → confirmed → shipped → delivered)."*

**Login/Register screens:**
> *"Build Login and Register screens with the same logic as the web app. On successful login, save JWT to expo-secure-store and navigate to the Home tab."*

**Profile screen:**
> *"Build the Profile screen: avatar (using expo-image-picker to change), name, email, saved addresses list, Logout button. For sellers, add a link to Seller Dashboard."*

**Seller screens:**
> *"Build Seller Dashboard, My Listings, Add Product, and Edit Product screens for the mobile app. Add Product screen uses expo-image-picker for image selection before uploading to Cloudinary."*

### Step D5 — Push notifications

Tell Claude Code:
> *"Set up Expo push notifications: on login, request notification permission and register the device push token, POST the token to /api/users/:id with field expo_push_token. In the backend, when creating order notifications, use the Expo Push API to send push notifications to the seller's device."*

### Step D6 — Test on device

1. Install **Expo Go** on your Android or iOS phone (free from app stores)
2. Run in your terminal: `npx expo start`
3. Scan the QR code with your phone camera (iOS) or Expo Go app (Android)
4. Your app loads instantly — no build needed

### Step D7 — Push to GitHub

Tell Claude Code:
> *"Create a GitHub repo called marketplace-mobile and push this Expo project."*

---

## 9. Plan E — Deployment

**All tools free. Do this after Plans B, C, D are working locally.**

### Step E1 — Deploy backend to Render

1. Go to [render.com](https://render.com) → **New Web Service**
2. Connect your `marketplace-backend` GitHub repo
3. Configure:
   - **Build Command:** `npm install`
   - **Start Command:** `node src/index.js`
   - **Environment:** Node
   - **Plan:** Free
4. Go to **Environment** tab → add all `.env` variables
5. Click **Deploy**
6. Copy your Render URL (e.g., `https://marketplace-backend.onrender.com`)

> Note: Free Render instances sleep after 15 minutes of inactivity. They wake up in ~30 seconds on the next request. Acceptable for development and early users.

### Step E2 — Configure Stripe webhook

1. Go to [stripe.com](https://stripe.com) → Developers → Webhooks
2. Add endpoint: `https://your-render-url.onrender.com/api/payments/webhook`
3. Select events: `payment_intent.succeeded`, `payment_intent.payment_failed`
4. Copy the webhook signing secret → add to Render environment as `STRIPE_WEBHOOK_SECRET`

### Step E3 — Deploy web frontend to Vercel

1. Go to [vercel.com](https://vercel.com) → **Import Project**
2. Connect your `marketplace-web` GitHub repo
3. Add environment variable:
   - `REACT_APP_API_URL` = your Render backend URL
4. Click **Deploy**
5. Vercel gives you a URL like `https://marketplace-web.vercel.app`
6. Go back to Render → update `CLIENT_URL` env variable to this Vercel URL

### Step E4 — Update CORS

Tell Claude Code:
> *"Update my Express CORS configuration to allow requests from my Vercel frontend URL and localhost:3000."*

Redeploy on Render (auto-triggers on GitHub push).

### Step E5 — Mobile builds with EAS

Tell Claude Code:
> *"Install EAS CLI globally with `npm install -g eas-cli`. Log in with `eas login`. Run `eas build:configure` to set up the build profile. Then run `eas build --platform android --profile preview` to generate an APK I can install on my phone for testing."*

EAS gives 30 free builds/month. The Android build takes ~10 minutes and gives you a downloadable APK.

### Step E6 — Verify end-to-end

Test this full flow after deployment:
1. Register as a seller on the web app
2. Add a product with image
3. Register as a buyer (use incognito browser)
4. Search and find the product
5. Add to cart → checkout → use Stripe test card `4242 4242 4242 4242`
6. Verify seller receives an order notification
7. Seller updates order status to "shipped"
8. Buyer sees status update in order history

### Deployment summary

| Service | URL pattern | Auto-deploys on |
|---|---|---|
| Backend | `https://marketplace-backend.onrender.com` | GitHub push to main |
| Web frontend | `https://marketplace-web.vercel.app` | GitHub push to main |
| Database | Supabase project URL | Always live |
| Mobile (test) | Expo Go QR code | `npx expo start` |
| Mobile (APK) | EAS download link | `eas build` command |

---

## 10. Agent Prompt Templates

Use these exact prompts with Claude Code or Claude (this chat).

### When you hit an error
> *"I got this error in my [backend/frontend/mobile] app: [paste error message]. Here is the relevant code: [paste code]. Fix it and explain what was wrong."*

### When you want to add a new feature
> *"Add [feature name] to my marketplace app. It should work like this: [describe behavior]. The backend endpoint should be [method] [path]. Update the frontend to call this endpoint and show [describe UI]."*

### When you want to understand the code
> *"Explain what this code does in simple terms, without technical jargon: [paste code]"*

### When something isn't connecting
> *"My React frontend is not receiving data from the backend. Frontend calls [endpoint]. Backend code is [paste]. Frontend code is [paste]. Debug this and fix it."*

### When you want to test an API
> *"Write me the curl commands to test all my Auth API endpoints locally on port 5000."*

### When you are ready for a new module
> *"I have completed the [module name] module. Now build the [next module] module following the same code patterns and folder structure as the existing code."*

---

## 11. Execution Order & Timeline

### Correct build order
```
Week 1    → Set up all accounts + Plan A (Database)
Week 2-3  → Plan B Steps B1–B7 (Core backend: Auth, Users, Products, Media)
Week 4-5  → Plan B Steps B8–B14 (Orders, Payments, Reviews, Notifications)
Week 6-7  → Plan C Steps C1–C5 (Web app base + auth + routing)
Week 8-9  → Plan C Steps C6–C8 (All web pages)
Week 10   → Plan E Steps E1–E4 (Deploy backend + web)
Week 11-12 → Plan D Steps D1–D5 (Mobile app)
Week 13   → Plan D Steps D6–D7 + Plan E Steps E5–E6 (Mobile build + full test)
```

### Milestones

| Milestone | When | What you can do |
|---|---|---|
| Database live | End of Week 1 | See your tables in Supabase |
| API working | End of Week 5 | Test all endpoints with curl |
| Web app live | End of Week 10 | Full buyer + seller flow in browser |
| Mobile app testing | End of Week 12 | Run app on your own phone |
| Production ready | End of Week 13 | Share with real users |

---

## 12. Free Account Setup Checklist

Complete this on Day 1 before writing any code.

- [ ] [github.com](https://github.com) — Create account, install Git on computer
- [ ] [supabase.com](https://supabase.com) — Create account + new project named `marketplace`
- [ ] [vercel.com](https://vercel.com) — Create account, connect to GitHub
- [ ] [render.com](https://render.com) — Create account, connect to GitHub
- [ ] [cloudinary.com](https://cloudinary.com) — Create account, copy Cloud Name, API Key, API Secret
- [ ] [stripe.com](https://stripe.com) — Create account, go to test mode, copy secret key
- [ ] [resend.com](https://resend.com) — Create account, get free API key (3,000 emails/month)
- [ ] [expo.dev](https://expo.dev) — Create account
- [ ] Install on your computer:
  - [ ] Node.js v18+ ([nodejs.org](https://nodejs.org))
  - [ ] VS Code ([code.visualstudio.com](https://code.visualstudio.com))
  - [ ] Git ([git-scm.com](https://git-scm.com))
  - [ ] Claude Code: `npm install -g @anthropic/claude-code`
- [ ] Install on your phone:
  - [ ] Expo Go (from Play Store or App Store)

---

## Quick Reference — What to ask Claude

| You want to | Ask Claude |
|---|---|
| Generate database SQL | "Generate the full SQL schema for my marketplace database with all 11 tables" |
| Start the backend | "Write the Bolt.new prompt for my marketplace backend" |
| Debug an error | "Fix this error: [paste error]" |
| Add a feature | "Add [feature] to my marketplace. Describe the API and frontend changes needed." |
| Write a prompt for Claude Code | "Write me a Claude Code prompt to build [module]" |
| Understand code | "Explain this code simply: [paste]" |
| Test an API | "Write curl test commands for my [module] API" |
| Next step | "I finished [step]. What should I do next?" |

---

*This plan was generated for a cross-platform e-commerce marketplace using entirely free tools. All AI agent prompts in this document are ready to paste directly into Claude Code or Claude chat.*
