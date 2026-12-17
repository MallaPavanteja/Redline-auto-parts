# 🏎️ Redline Auto Parts – Automobile Spare Parts E-Commerce Website

![React](https://img.shields.io/badge/React-18.3-blue)
![Vite](https://img.shields.io/badge/Vite-5.4-purple)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)
![Version](https://img.shields.io/badge/Version-11-red)
![Status](https://img.shields.io/badge/Status-Demonstration-orange)

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Customer Module](#customer-module)
- [Administrator Module](#administrator-module)
- [Product Catalog](#product-catalog)
- [Coupons and Discounts](#coupons-and-discounts)
- [Payment Module](#payment-module)
- [AI Assistant](#ai-assistant)
- [Data Storage and Security](#data-storage-and-security)
- [Screenshots](#screenshots)
- [Demonstration Workflow](#demonstration-workflow)
- [Testing Checklist](#testing-checklist)
- [Deployment](#deployment)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

## Project Overview

Redline Auto Parts is a React-based automobile spare parts e-commerce demonstration designed to simplify the process of discovering, selecting and purchasing automotive components. The application provides a vehicle selection interface, searchable product catalog, shopping cart, wishlist, customer authentication, administrative inventory management, coupon-based discounts and multiple checkout options.

The project combines a red-and-black automotive visual identity with light and dark themes. It demonstrates the customer shopping journey and the merchant's inventory and billing workflow in one application. An optional OpenAI-powered assistant helps users explore products and understand store features, with local rule-based assistance available when the AI service is unavailable.

This is an educational and portfolio project, not a production-ready commercial store. Prices, stock, warranty statements and receipts are demonstration data. Vehicle selection does not guarantee actual part compatibility.

## Objectives

1. Provide an accessible digital catalog for automobile spare parts.
2. Simplify product discovery through search, categories and vehicle selection.
3. Demonstrate account registration, login validation and password recovery.
4. Implement wishlist, shopping cart and coupon management.
5. Demonstrate cash, card and UPI checkout workflows.
6. Enable administrators to manage prices, inventory and local customer records.
7. Provide interactive customer assistance through an optional AI integration.
8. Build a responsive interface using reusable React components.

## Key Features

| Feature | Description |
| --- | --- |
| Homepage | Automotive image carousel and product browsing interface |
| Vehicle selection | 28 car brands and multiple models |
| Product catalog | 42 spare parts across eight categories |
| Search | Immediate matching product results |
| Authentication | Customer registration, login and incorrect-password validation |
| Password recovery | Reset using a previously configured recovery code |
| Wishlist | Save favorite products for later browsing |
| Shopping cart | Quantity management, stock checks and price calculation |
| Coupons | Manually applied fixed-value discounts with minimum cart totals |
| Checkout | Customer login required before purchase |
| Payments | Cash and card simulations; UPI QR with no automatic verification |
| Administration | Price and stock editing, local customer activity and demo order history |
| AI assistant | Optional OpenAI integration and local FAQ fallback |
| Theme switch | Dark and light appearance modes |
| Warranty | Two-year warranty displayed as a demonstration store policy |

## Technology Stack

| Technology | Purpose |
| --- | --- |
| React 18.3 | Component-based user interface and state management |
| JavaScript ES modules | Application logic and event handling |
| HTML5 | Document structure and forms |
| CSS3 | Layout, responsive styling and themes |
| Vite 5.4 | Development server and production bundling |
| Node.js / npm | Development runtime and dependency management |
| qrcode.react 4.2 | UPI QR code generation |
| Web Crypto API | Local password hashing using PBKDF2 and SHA-256 |
| Browser localStorage | Local persistence of accounts, inventory, wishlist and demo orders |
| OpenAI API | Optional conversational customer assistance |

No Express server, MySQL, MongoDB or centralized database is included in this version.

## System Architecture

```mermaid
flowchart TD
    U[Customer or administrator] --> R[React user interface]
    R --> C[Catalog and vehicle selection]
    R --> A[Local authentication]
    R --> W[Wishlist and cart]
    W --> P[Coupons and checkout]
    P --> O[Local demo receipt]
    R --> D[Admin dashboard]
    A --> L[(Browser localStorage)]
    O --> L
    D --> L
    R --> V[Vite development middleware]
    V --> AI[Optional OpenAI API]
    V --> S[Merchant UPI settings file]
```

The React frontend handles most application logic. Vite development middleware provides two optional server-side endpoints. There is no production API for authentication, orders or inventory.

## Project Structure

```text
auto-spares/
├── src/
│   ├── App.jsx                 # Main application and components
│   ├── main.jsx                # React entry point
│   └── style.css               # Themes and application styling
├── public/
│   └── parts/                  # WebP and SVG spare part assets
├── design-preview/
│   ├── homepage.png            # Homepage design reference
│   └── login-checkout.png      # Login and checkout design reference
├── .env.example                # Environment configuration template
├── index.html                  # HTML entry point
├── package.json                # Dependencies and npm scripts
├── vite.config.js              # Vite configuration and API middleware
└── README.md                   # Project documentation
```

## Installation and Setup

### Prerequisites

- Node.js 22 LTS or another compatible supported Node.js release
- npm
- A modern browser such as Chrome, Edge or Firefox
- Git (optional, for cloning the repository)
- VS Code or another code editor (optional)

### 1. Download or clone

Download the project ZIP and extract it. Alternatively, after publishing to GitHub, replace `YOUR_USERNAME` and the repository name below with your actual repository details.

```bash
git clone https://github.com/YOUR_USERNAME/redline-auto-parts.git
```

Open the folder containing `package.json`. If your extracted project contains an `auto-spares` subfolder, enter it first:

```bash
cd auto-spares
npm install
npm run dev
```

Open the local URL printed in the terminal, usually `http://localhost:5173`.

### 2. Optional environment configuration

Copy `.env.example` to `.env` in the same directory as `package.json`.

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS / Linux:

```bash
cp .env.example .env
```

Configure the following values locally:

```env
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
PAYMENT_SETTINGS_KEY=replace-with-your-own-long-private-secret
```

The OpenAI key is optional. Without it, the assistant uses local FAQ responses. The payment settings secret is needed to update the merchant UPI ID through the development server. Restart Vite after changing environment variables. Never commit real secrets to GitHub.

### 3. Production build

```bash
npm run build
```

Vite generates static frontend assets in `dist/`. The development middleware is not included in this static build.

### Troubleshooting

- **ENOENT / package.json missing:** Open the correct project folder and run `dir` (Windows) or `ls` (macOS/Linux) to confirm `package.json` exists.
- **Missing dependencies:** Run `npm install` before starting the server.
- **Port already in use:** Open the alternative URL printed by Vite.
- **Login fails on a phone:** Browser cryptography requires a secure context. Use localhost or a properly configured HTTPS connection.
- **AI unavailable:** Check the environment file, API access and development server; local help remains available.

## Customer Module

Customers can browse products without logging in. They can select a car brand and model, search for spare parts, save items to their wishlist and add products to the cart. Login is required to access checkout.

### Registration and login

1. Open Login and select Create an account.
2. Enter an email address and a password of at least eight characters.
3. Set a recovery code of at least eight characters and keep it private.
4. Register and sign in.
5. Use the same credentials for subsequent logins in the same browser and origin.

Incorrect credentials produce an error. Forgot password allows a local password reset using the recovery code. No email verification or email-based reset service is implemented.

## Administrator Module

The administrator uses the same login interface with the reserved demonstration email `admin@redline.local`. On first use in a fresh browser, configure a private password and recovery code. There is no universal default password to publish.

Administrator capabilities include:

- View products and edit their prices and available stock.
- View locally recorded customer accounts, login counts and last login times.
- Delete local customer records while retaining demo order and coupon history.
- Review V11 demonstration purchase history and earnings.
- Configure the merchant UPI ID using the private payment settings key.

These controls are browser-local demonstrations, not secure server-enforced administrator permissions.

## Product Catalog

| Category | Example products | Count |
| --- | --- | ---: |
| Engine | Oil filter, spark plug, timing belt, piston | 8 |
| Brakes | Brake pads, brake disc, brake caliper | 5 |
| Suspension & Steering | Shock absorber, control arm, wheel bearing | 6 |
| Body Parts | Headlight, bumper, side mirror, bonnet | 6 |
| HVAC | AC compressor, cabin filter, condenser | 4 |
| Transmission | Clutch kit, CV joint, gearbox mount | 4 |
| Electrical | Battery, alternator, starter motor | 5 |
| Accessories | Wiper blade, floor mat, car cover | 4 |
| **Total** | | **42** |

Supported brand selections include Audi, BMW, Hyundai, Honda, Kia, Mahindra, Maruti Suzuki, Tata, Toyota, Volkswagen and others. Product images are illustrative and should not be treated as verified manufacturer images. Confirm OEM part numbers and fitment before any real purchase.

## Coupons and Discounts

Version 11 uses manually applied coupons instead of automatic percentage discounts.

| Coupon | Discount | Minimum subtotal |
| --- | ---: | ---: |
| REDLINE100 | ₹100 | ₹500 |
| WELCOMEBACK150 | ₹150 | ₹1,000 |
| AUTO200 | ₹200 | ₹2,000 |
| DRIVE250 | ₹250 | ₹3,000 |

Coupons are single-use per local customer account and are consumed only when a demo order is completed. Customers can apply or remove a coupon in the cart. Eligibility depends on the cart subtotal and recorded redemption history.

```text
Subtotal = Sum of (unit price × quantity)
Total = Subtotal − eligible coupon discount
```

## Payment Module

### Cash

Enter the amount received. The interface calculates the remaining amount or change due. Completing the demo bill creates a local receipt and reduces local inventory.

### Card / POS

Demonstrates a card billing workflow without collecting card numbers or integrating a payment gateway. Completion is simulated.

### UPI / QR

After the merchant UPI ID is configured, the application generates a QR code and a UPI payment link compatible with supported payment apps such as PhonePe, Google Pay, Paytm and BHIM. A real payment app may initiate a real transfer. The website does not verify transfers and does not create paid UPI orders. Do not send real money during a demonstration.

## AI Assistant

The floating assistant helps users with product information, prices, stock, warranty, coupons, account recovery and checkout. When an OpenAI API key is configured, the frontend sends messages and catalog context to the Vite middleware. Otherwise, local keyword-based responses are used.

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/api/chat` | POST | Optional OpenAI-powered assistance |
| `/api/payment-settings` | GET | Read configured merchant UPI ID |
| `/api/payment-settings` | POST | Update UPI ID using private settings key |

These endpoints run on the Vite development server. The AI endpoint is not production-hardened or rate-limited; avoid exposing it publicly with a real API key.

## Data Storage and Security

The application uses browser localStorage for account records, password hashes, inventory overrides, wishlist, customer activity and demonstration receipts. Password hashing uses PBKDF2 with SHA-256, random salts and 600,000 iterations. Recovery codes are also hashed locally.

The development server saves the merchant UPI ID in `.payment-settings.json`. API keys remain in server-side environment configuration. Browser-local records can be modified or cleared by the browser user and are not shared between devices. Hashing alone does not make this a secure authentication system.

Before publishing, create a `.gitignore` containing:

```gitignore
node_modules/
dist/
.env
.env.*
!.env.example
.payment-settings.json
*.log
```

## Screenshots

The supplied project includes the following design previews. They are design references, not verified screenshots of the latest running V11 application.

### Homepage design

![Homepage design preview](design-preview/homepage.png)

### Login and checkout design

![Login and checkout design preview](design-preview/login-checkout.png)

For a final portfolio presentation, capture current screenshots of the homepage, catalog, cart, login, admin dashboard and AI assistant and add them to this section.

## Demonstration Workflow

1. Start the project using `npm run dev`.
2. Present the homepage carousel and switch between light and dark themes.
3. Select a vehicle and search for a product such as Brake pads.
4. Save a product to the wishlist and add items to the cart.
5. Apply an eligible coupon and explain the updated total.
6. Register a demonstration customer and show incorrect-password validation.
7. Complete a simulated cash bill and display the receipt.
8. Sign in as administrator and demonstrate price and stock editing, customer activity and purchase history.
9. Open the assistant and ask about a product, its price or warranty.
10. Explain the distinction between the demo checkout and real payment verification.

## Testing Checklist

The following are recommended manual test cases; they are not a claim of completed testing.

| Test | Expected result |
| --- | --- |
| Register with valid details | Local account created |
| Login with wrong password | Error displayed |
| Reset with correct recovery code | Password updated |
| Search for a part | Matching products displayed |
| Toggle theme | Interface appearance changes |
| Add/remove wishlist item | Wishlist updates |
| Increase quantity beyond stock | Stock limit enforced |
| Apply eligible coupon | Total decreases |
| Reuse redeemed coupon | Coupon rejected |
| Checkout without login | Login required |
| Cash below total | Completion unavailable |
| Complete demo bill | Receipt saved and stock reduced |
| Cancel payment | No new order created |
| Check UPI status | Verification remains pending |
| Edit price as admin | Local catalog price updates |
| AI key unavailable | Local help response |

## Deployment

The frontend can be built and deployed to a static hosting service such as Vercel, Netlify or GitHub Pages. Set the project root to the folder containing `package.json`, use `npm run build` as the build command and `dist` as the output directory. For GitHub Pages repository subpaths, configure Vite's base path and adapt root-relative asset paths before deploying.

Static hosting alone does not provide the Vite middleware endpoints. The AI integration and shared UPI settings require a separately implemented production backend. Local FAQ help can still operate without the AI endpoint. No live deployment URL is supplied with this archive.

## Limitations

- Authentication, customer analytics and inventory are local demonstrations.
- No centralized database, server-side authorization or real order fulfillment.
- Vehicle selection does not verify manufacturer-specific fitment.
- No verified payment gateway or automatic UPI confirmation.
- Prices, stock, warranty and product images are illustrative.
- External carousel images require internet access.
- The optional AI service requires API access and may incur usage costs.
- Design previews may differ from the current application.

## Future Enhancements

1. Node.js production backend with secure authentication and role-based authorization.
2. Centralized database for users, products, inventory and orders.
3. Verified payment gateway integration with server-side webhooks.
4. OEM part number and vehicle-specific compatibility database.
5. Email verification, secure password reset and order notifications.
6. Shipping address management, tracking and order fulfillment.
7. Product reviews, ratings and advanced filtering.
8. Sales reports and centralized customer analytics.
9. Automated unit, integration and end-to-end tests.
10. Production monitoring, rate limiting and accessibility improvements.

## Contributing

Fork the repository, create a feature branch, implement and test changes, then submit a pull request. Do not include credentials, personal customer information or merchant payment settings in commits.

```bash
git checkout -b feature/my-improvement
git add .
git commit -m "Describe the improvement"
git push origin feature/my-improvement
```

## Acknowledgements

- React and Vite for the frontend development ecosystem.
- qrcode.react for QR code rendering.
- OpenAI for optional AI assistance.
- Unsplash for externally referenced automotive carousel images.

No explicit software license is included in the supplied archive. Add a license only after confirming ownership and the intended reuse terms, including rights to third-party images.

---

**Redline Auto Parts V11 — Automobile spare parts e-commerce demonstration built with React and Vite.**
