# vrumo

Modern, responsive web application built with **React 19**, **Vite 7**, **Tailwind CSS v4**, and **Framer Motion**, configured for deployment on Vercel.

## Tech Stack

- **Framework:** React 19, React Router v7
- **Build Tool:** Vite 7
- **Styling & Animation:** Tailwind CSS v4, Framer Motion, Lucide React
- **Linting:** ESLint 9
- **Deployment:** Vercel (`vercel.json`)

## Repository Structure

```text
vrumo/
├── public/               # Static assets and logo
├── src/
│   ├── assets/           # Media assets
│   ├── components/       # Reusable UI components
│   ├── pages/            # Route-level page components
│   ├── api.js            # API client helpers
│   ├── App.jsx           # Root application component
│   └── main.jsx          # Entry point
├── index.html
├── package.json
└── vercel.json
```

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Build for production:
   ```bash
   npm run build
   ```
