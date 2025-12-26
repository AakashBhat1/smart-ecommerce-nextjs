Apna Store – Next.js E-Commerce Application

Apna Store is a simple and modern e-commerce web application built using Next.js, React, TypeScript, and Snipcart. The project demonstrates core concepts of a headless e-commerce setup, including product listing, cart management, static site generation, and a responsive user interface.

This project is developed for academic, learning, and portfolio purposes.

✨ Features

Product listing with images, price, and description

Shopping cart and checkout powered by Snipcart

Static site generation using getStaticProps

Responsive UI with SCSS Modules

Global layout with reusable Header and Footer

Type-safe components using TypeScript

🛠 Tech Stack

Framework: Next.js (v11)

Frontend: React 17, TypeScript

Styling: SCSS Modules

E-commerce: Snipcart

Build Tool: Webpack (via Next.js)
Project Structure
├── pages/
│   ├── index.tsx
│   └── _app.tsx
├── components/
│   ├── Header.tsx
│   ├── Footer.tsx
│   ├── Product.tsx
│   ├── ProductList.tsx
│   ├── Jumbotron.tsx
│   └── Contact.tsx
├── styles/
│   ├── *.module.scss
│   └── globals.scss
├── public/
│   └── images & icons
├── package.json
└── README.md
How to Run the Project
1️⃣ Use correct Node version (important)
nvm use 16

2️⃣ Install dependencies
npm install

3️⃣ Add Snipcart API key

Create .env.local:

NEXT_PUBLIC_SNIPCART_API_KEY=your_api_key_here

4️⃣ Start development server
npm run dev


Open:

http://localhost:3000
