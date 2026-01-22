# Serenity Webcrafts Website

> Modern web design agency platform showcasing service packages, client onboarding, and professional web development solutions.

[![React](https://img.shields.io/badge/React-19.1.1-blue?logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9.5-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4.0-38bdf8?logo=tailwind-css)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-Private-red)](LICENSE)

## 📋 Table of Contents

- [Serenity Webcrafts Website](#serenity-webcrafts-website)
  - [📋 Table of Contents](#-table-of-contents)
  - [🌟 Overview](#-overview)
  - [✨ Features](#-features)
    - [Current Features (Phase 1)](#current-features-phase-1)
    - [Upcoming Features (Phase 2)](#upcoming-features-phase-2)
  - [🛠️ Tech Stack](#️-tech-stack)
  - [🚀 Getting Started](#-getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
  - [📜 Available Scripts](#-available-scripts)
    - [`npm start`](#npm-start)
    - [`npm test`](#npm-test)
    - [`npm run build`](#npm-run-build)
    - [`npm run eject`](#npm-run-eject)
  - [📁 Project Structure](#-project-structure)
  - [🎯 Development Status](#-development-status)
    - [✅ Phase 1: Frontend (Complete)](#-phase-1-frontend-complete)
    - [🔄 Phase 2: Backend (In Planning)](#-phase-2-backend-in-planning)
  - [🌐 Deployment](#-deployment)
  - [🤝 Contributing](#-contributing)
  - [📖 Documentation](#-documentation)
  - [📄 License](#-license)
  - [📞 Contact](#-contact)

## 🌟 Overview

**Serenity Webcrafts** is a modern, responsive Single Page Application (SPA) built for a web design agency. The platform provides an elegant showcase of web development services, interactive pricing packages, and a comprehensive client onboarding system.

![Landing page screenshot](./src/assets/landingpage.png)



**Live Site**: [http://serenity-webcrafts.com.au/](http://serenity-webcrafts.com.au/)

## ✨ Features

### Current Features (Phase 1)

- **🎨 Modern UI/UX** - Beautiful, responsive design with Tailwind CSS
- **📱 Mobile-First** - Optimized for all devices and screen sizes
- **🚀 Fast Performance** - Optimized bundle size and loading times
- **📦 Service Packages** - Three-tier pricing (Starter, Professional, Enterprise)
- **📝 Client Questionnaire** - Multi-step onboarding form for project requirements
- **📧 Contact Form** - Professional contact page for inquiries
- **🔔 Toast Notifications** - Custom notification system for user feedback
- **🧭 Client-Side Routing** - Smooth navigation with React Router
- **♿ Accessible** - Built with semantic HTML and accessibility best practices
- **🔍 SEO Optimized** - Structured data and meta tags for search engines

### Upcoming Features (Phase 2)

- 💳 Payment integration (Stripe/PayPal)
- 🔐 User authentication and profiles
- 📊 Admin dashboard
- 💌 Email notifications
- 📈 Analytics integration
- 🗄️ Database integration

## 🛠️ Tech Stack

**Frontend:**
- React 19.1.1 with TypeScript
- React Router DOM 7.8.2
- Tailwind CSS 3.4.0
- React Testing Library

**Build Tools:**
- Create React App (React Scripts 5.0.1)
- PostCSS & Autoprefixer
- Web Vitals monitoring

**📚 For detailed technical documentation, see [TECH_STACK.md](./TECH_STACK.md)**

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Ebad-S/serneity-webcrafts-website.git
cd serenity-webcrafts-website
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload automatically when you make edits, and you'll see any lint errors in the console.

## 📜 Available Scripts

### `npm start`
Runs the app in development mode on [http://localhost:3000](http://localhost:3000).

### `npm test`
Launches the test runner in interactive watch mode.

### `npm run build`
Builds the app for production to the `build` folder. The build is optimized and minified for best performance.

### `npm run eject`
⚠️ **One-way operation!** Ejects from Create React App for full control over configuration.

## 📁 Project Structure

```
serenity-webcrafts-website/
├── public/              # Static assets
├── src/
│   ├── assets/         # Images and media files
│   ├── components/     # Reusable React components
│   │   ├── Footer.tsx
│   │   ├── Layout.tsx
│   │   └── ToastProvider.tsx
│   ├── pages/          # Route-based page components
│   │   ├── LandingPage.tsx
│   │   ├── PackagesPage.tsx
│   │   ├── QuestionnairePage.tsx
│   │   ├── ContactPage.tsx
│   │   ├── AboutPage.tsx
│   │   └── UserProfilePage.tsx
│   ├── hooks/          # Custom React hooks
│   ├── types/          # TypeScript type definitions
│   ├── utils/          # Utility functions
│   ├── App.tsx         # Root component
│   └── index.tsx       # Entry point
├── TECH_STACK.md       # Detailed technical documentation
└── package.json        # Dependencies and scripts
```

For the complete project structure with descriptions, see [TECH_STACK.md](./TECH_STACK.md#project-structure).

## 🎯 Development Status

### ✅ Phase 1: Frontend (Complete)
- React SPA with TypeScript
- Responsive UI components
- Client-side routing
- Toast notification system
- Service package displays
- Contact and questionnaire forms

### 🔄 Phase 2: Backend (In Planning)
- Backend API development
- Payment gateway integration
- User authentication system
- Database integration
- Admin dashboard
- Email notification service

## 🌐 Deployment

This project is production-ready and can be deployed to:

- **Netlify** - Drag and drop the `build` folder
- **Vercel** - Connect your GitHub repository
- **AWS S3 + CloudFront** - Static hosting with CDN
- **Traditional Hosting** - Upload the `build` folder via FTP

Build the production version:
```bash
npm run build
```

The optimized production build will be in the `build/` folder.

## 🤝 Contributing

This is a private project for Serenity Webcrafts. If you're part of the team:

1. Create a feature branch: `git checkout -b feature/your-feature-name`
2. Commit your changes: `git commit -m 'Add some feature'`
3. Push to the branch: `git push origin feature/your-feature-name`
4. Open a Pull Request

## 📖 Documentation

- **[TECH_STACK.md](./TECH_STACK.md)** - Comprehensive technical documentation including:
  - Complete technology stack breakdown
  - Detailed project structure
  - Routing architecture
  - Design system and theming
  - Testing strategy
  - Performance metrics
  - Future enhancements

- **[.NOTES.md](./.NOTES.md)** - Development notes and planning
- **[instructions_1.md](./instructions_1.md)** - Development instructions
- **[Report_phase_1.md](./Report_phase_1.md)** - Phase 1 completion report

## 📄 License

This project is private and proprietary to Serenity Webcrafts.

## 📞 Contact

**Serenity Webcrafts**  
Website: [http://serenity-webcrafts.com.au/](http://serenity-webcrafts.com.au/)

---

*Last Updated: January 22, 2026*
