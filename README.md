# Cherry-Store

A full-stack MERN e-commerce platform with two faces: a customer storefront and an admin dashboard. Shoppers browse products, manage a cart, check out with PayPal, and track orders; admins manage products, orders, and featured content.

## Features

### Storefront
- Product browsing with search and filtering
- Shopping cart with add, update, and remove
- Checkout with PayPal
- Order history and order details
- Product reviews
- Multiple saved delivery addresses
- User registration and login with JWT authentication

### Admin Dashboard
- Product management (create, update, delete, image upload via Cloudinary)
- Order management and order status updates
- Featured products / homepage content management

## Tech Stack

- **Frontend:** React 18, Vite, Redux Toolkit, React Router, Tailwind CSS, shadcn/ui (Radix)
- **Backend:** Node.js, Express, MongoDB, Mongoose
- **Auth:** JSON Web Tokens (JWT), bcrypt password hashing
- **Payments:** PayPal (paypal-rest-sdk)
- **Media:** Cloudinary image uploads (multer)

## Project Structure

```
Cherry-Store/
├── client/            # React + Vite storefront and admin UI
│   └── src/
│       ├── pages/     # shopping-view, admin-view, auth pages
│       ├── components/# Reusable UI components
│       └── store/     # Redux Toolkit slices
└── server/            # Express API
    ├── controllers/   # auth, shop, admin, common
    ├── routes/        # auth, shop, admin, common
    ├── models/        # User, Product, Cart, Order, Review, Address, Feature
    └── helpers/       # Cloudinary, PayPal
```

## Getting Started

### Prerequisites

- Node.js 18+
- A MongoDB database (local or Atlas)
- PayPal developer credentials and a Cloudinary account (for checkout and image uploads)

### 1. Clone the repository

```bash
git clone https://github.com/kailash1354/Cherry-Store.git
cd Cherry-Store
```

### 2. Run the server

```bash
cd server
npm install
```

Create a `.env` file in `server/` with these variable **names** (values are yours alone):

```env
MONGODB_URI="your_mongodb_connection_string"
PORT=5000
CLOUDINARY_CLOUD_NAME="your_cloudinary_cloud_name"
CLOUDINARY_API_KEY="your_cloudinary_api_key"
CLOUDINARY_API_SECRET="your_cloudinary_api_secret"
PAYPAL_CLIENT_ID="your_paypal_client_id"
PAYPAL_CLIENT_SECRET="your_paypal_client_secret"
PAYPAL_MODE="sandbox"
```

Then start it:

```bash
npm run dev
```

### 3. Run the client

```bash
cd client
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

> Never commit `.env` files. They are git-ignored; no secrets are stored in this repository.

## License

ISC
