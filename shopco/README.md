# SHOP.CO

An online clothing shop built with React, Vite and Firebase. It sells Bangladeshi-themed shirts, t-shirts and polos, shows prices in Taka (৳), and takes orders with Cash on Delivery.

I built it during my web development internship, starting from a Figma e-commerce design.

## Features

- Home page with new arrivals, top selling products, dress styles and customer reviews
- Shop page with search, filters (type, price, colour, size, dress style), sorting and pages
- Product page with a photo gallery that changes with the chosen colour, a Bangladeshi size guide (inches or cm), reviews and FAQs
- Cart saved in the browser, with a 20% discount and promo codes (`BANGLA10`, `SHOPCO10`)
- Checkout for all 64 districts of Bangladesh, with a flat ৳120 delivery fee
- Sign up, log in and password reset with Firebase Authentication
- "My Account" page with the customer's order history
- Admin panel to manage orders (change status) and products (add, edit, delete)
- Info pages for the footer links (About, Delivery, Terms, Privacy, FAQ and more)

## Tech used

- React 19 and React Router 7
- Vite 8
- Firebase Authentication and Cloud Firestore
- Plain CSS, one file per component or page
- oxlint for linting

## Run it on your computer

You need Node.js 20.19 or newer.

```
npm install
npm run dev
```

Then open http://localhost:5173.

The site works straight away because it connects to my Firebase project, `shopco-332`. To use your own project, see "Firebase setup" below.

Other commands:

| Command | What it does |
|---|---|
| `npm run build` | Builds the site into the `dist` folder |
| `npm run preview` | Serves the `dist` folder so you can check the build |
| `npm run lint` | Checks the code with oxlint |
| `npm run build:preview` | Builds a version with `/#/` URLs that works on any static host, even from a sub-folder |

## Folder structure

```
shopco/
├── public/               favicon and the Netlify redirect file
├── src/
│   ├── assets/           fonts, icons and images
│   ├── components/       parts used on many pages (Header, Footer, ProductCard, ...)
│   ├── context/          shared state: logged-in user, cart, products
│   ├── data/             demo products, reviews, districts, info page text
│   ├── hooks/            small reusable React hooks
│   ├── lib/              Firestore helpers for orders, products and images
│   ├── pages/            one file per page, plus sub-folders for bigger pages
│   │   ├── admin/        admin panel tabs and the product form
│   │   ├── product/      reviews and size guide of the product page
│   │   └── shop/         filter sidebar of the shop page
│   ├── styles/           global styles, fonts and colours
│   ├── App.jsx           routes
│   ├── firebase.js       Firebase connection
│   └── main.jsx          entry point
├── firestore.rules       database security rules
├── vercel.json           sends every URL to index.html on Vercel
└── .env.example          template for your own Firebase settings
```

## Pages

| URL | Page |
|---|---|
| `/` | Home |
| `/shop` | All products, with filters |
| `/product/:id` | Product details |
| `/cart` | Cart |
| `/checkout` | Checkout (Cash on Delivery) |
| `/login`, `/signup` | Log in and sign up |
| `/account` | The customer's orders (must be logged in) |
| `/admin` | Admin panel (admin users only) |
| `/info/:page` | Footer pages, for example `/info/terms` |

## Firebase setup

The site uses three Firestore collections:

- `users`: name, email and role (`customer` or `admin`) for each account
- `products`: the products shown in the shop
- `orders`: every order placed at checkout

To use your own Firebase project:

1. Create a project at https://console.firebase.google.com and add a Web app.
2. In **Authentication**, turn on the **Email/Password** sign-in method.
3. In **Firestore Database**, create a database.
4. Open **Firestore Database > Rules**, paste the contents of `firestore.rules`, and click **Publish**.
5. Copy `.env.example` to a new file called `.env` and fill in the values from **Project settings > Your apps**.
6. Restart `npm run dev`.

The Firebase web config is not a secret, because it only identifies the project. The data is protected by `firestore.rules`: only admins can change products or orders, and customers can only read their own orders.

### Make yourself the admin

1. Sign up on the site.
2. In the Firebase console, open **Firestore Database > users** and find your document.
3. Change `role` from `customer` to `admin`.
4. Log out and log in again. The account menu now shows **Admin Panel**.

### Products

Until the `products` collection has something in it, the shop shows the demo products from `src/data/products.js`. In the admin panel, open **Products** and click **Import demo products** once. After that you can edit, delete and add products. Each colour can have up to 2 pictures of its own; colours without pictures show the main ones. Product pictures are shrunk and saved inside the product document, so Firebase Storage is not needed, but one product must stay under Firestore's 1 MB limit (the form checks this).

## Deploying

Run `npm run build` and upload the `dist` folder. The site uses normal URLs like `/shop`, so the host must send every URL to `index.html`:

- Vercel: `vercel.json` already does this.
- Netlify: `public/_redirects` already does this.
- Other hosts: use `npm run build:preview` instead, which uses `/#/shop` style URLs.
