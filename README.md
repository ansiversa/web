# web.ansiversa.com --- Ansiversa Web Application

The **Web App** is the main public-facing interface of the Ansiversa
ecosystem.\
Users can explore platforms, take quizzes, use mini‑apps, manage
accounts, and access all public features of Ansiversa.

Built using **Astro**, styled with **Tailwind CSS**, powered by
**Alpine.js**, and connected to the **Core API**.

------------------------------------------------------------------------

## 🚀 Tech Stack

  Layer              Technology
  ------------------ --------------
  Framework          Astro
  Styling            Tailwind CSS
  State Management   Alpine.js
  API                Core API
  Deployment         Vercel

------------------------------------------------------------------------

## 📁 Project Structure

    web/
    │
    ├── src/
    │   ├── pages/                # Public-facing pages
    │   ├── layouts/              # Layout wrappers
    │   ├── components/           # UI components
    │   ├── stores/               # Alpine.js stores
    │   └── utils/                # Helper utilities
    │
    ├── public/                   # Static files
    ├── astro.config.mjs
    ├── package.json
    └── README.md

------------------------------------------------------------------------

## ⚙️ Installation

``` bash
npm install
```

------------------------------------------------------------------------

## 🏃‍♂️ Development

Start the local development server:

``` bash
npm run dev
```

The web app will run at:

    http://localhost:3000

------------------------------------------------------------------------

## 🔗 Core API Integration

The Web App communicates with the Core backend:

    https://core.ansiversa.com

Example:

``` ts
const response = await fetch(import.meta.env.PUBLIC_CORE_API_BASE_URL + "/api/data");
const result = await response.json();
```

Environment variable (production):

    PUBLIC_CORE_API_BASE_URL="https://core.ansiversa.com"

Local development:

    PUBLIC_CORE_API_BASE_URL="http://localhost:2000"

------------------------------------------------------------------------

## 🧱 Features

-   Platform → Subject → Topic navigation\
-   Quiz module (10 random questions)\
-   Roadmap view\
-   Mini‑apps (QR Generator, Price Checker, Resume Builder, etc.)\
-   Public account pages\
-   Fully responsive UI\
-   Uses shared Ansiversa component library

------------------------------------------------------------------------

## 🌐 Deployment (Vercel)

Deploy using:

``` bash
vercel --prod
```

------------------------------------------------------------------------

## 📦 Dependencies

``` json
{
  "astro": "^5.x",
  "@astrojs/vercel": "^9.x",
  "tailwindcss": "^3.x",
  "alpinejs": "^3.x"
}
```

------------------------------------------------------------------------

## 📜 License

Private --- Part of the Ansiversa ecosystem.