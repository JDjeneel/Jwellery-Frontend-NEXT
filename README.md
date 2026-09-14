# 💎 Kuchalag — Modern Jewellery E-Commerce Platform

A modern jewellery e-commerce frontend built with **Next.js, React, TypeScript, and Tailwind CSS**. The application is structured as a scalable storefront with reusable UI components and a foundation for API-driven product and commerce workflows.

> **Portfolio focus:** modern frontend engineering, component architecture, responsive UI, client-side data management, and production-oriented Next.js development.

## ✨ Highlights

- 💎 Jewellery-focused e-commerce storefront experience
- ⚡ Next.js App Router architecture
- 🧩 Reusable component-based UI
- 🎨 Tailwind CSS-based styling system
- 📦 TypeScript for maintainable, type-safe development
- 🔄 TanStack React Query for client-side data/query management
- 🌐 Axios-based HTTP client support
- 🔔 Toast notifications with Sonner
- 🎯 Icon systems using Lucide, React Icons, and Ant Design Icons
- 🧱 Radix/shadcn-style UI foundations
- 📱 Responsive interface designed for modern devices

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Next.js 16 | Full-stack React framework and App Router |
| React 19 | UI and component architecture |
| TypeScript | Static typing and maintainability |
| Tailwind CSS 4 | Styling and responsive UI |
| TanStack React Query | Server-state/query management |
| Axios | HTTP/API communication |
| Radix UI / shadcn | Accessible reusable UI primitives |
| Sonner | User notifications |
| ESLint | Code quality and linting |

## 🏗️ Architecture

The repository follows a modular Next.js structure with dedicated areas for application routes, reusable components, hooks, and shared libraries.

```text
Jwellery-Frontend-NEXT/
├── app/            # Next.js application routes and pages
├── components/     # Reusable UI components
├── hooks/          # Reusable React hooks
├── lib/            # Shared utilities and application logic
├── public/         # Static assets
├── next.config.ts  # Next.js configuration
├── components.json # UI component configuration
└── package.json    # Dependencies and scripts
```

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- npm

### Installation

```bash
git clone https://github.com/JDjeneel/Jwellery-Frontend-NEXT.git
cd Jwellery-Frontend-NEXT
npm install
```

### Development

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

### Production build

```bash
npm run build
npm start
```

### Lint

```bash
npm run lint
```

## 🧠 Engineering Focus

This project demonstrates several practices relevant to modern frontend development:

- **App Router:** structured Next.js routing and application organization.
- **Reusable UI:** shared components reduce duplication and make feature development easier to scale.
- **TypeScript:** stronger contracts and safer refactoring across the frontend.
- **Server-state tooling:** React Query provides a foundation for managing asynchronous API-backed data.
- **API-ready architecture:** Axios is included for communication with backend services.
- **Responsive design:** Tailwind utilities support consistent layouts across screen sizes.

## 🔮 Potential Extensions

- Product catalogue and category filtering
- Search and sorting
- Product detail and variant selection
- Shopping cart and checkout workflow
- Authentication and customer accounts
- Payment gateway integration
- Admin dashboard and inventory management
- Automated testing and CI/CD
- Production deployment with backend services

## 📌 Project Status

**Active frontend project.** The repository is positioned as the frontend layer of a modern jewellery-commerce application. Backend, payment, authentication, and other capabilities should only be considered implemented when their corresponding integrations are present in the codebase.

---

Built with **Next.js + React + TypeScript** by **Jeneel Dangi**.