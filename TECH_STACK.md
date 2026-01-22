# Serenity Webcrafts - Technical Documentation

## Project Overview

**Serenity Webcrafts** is a modern web design agency platform built as a Single Page Application (SPA). The project showcases web development services through an interactive, responsive website featuring service packages, client questionnaires, and contact forms.

**Live Domain**: http://serenity-webcrafts.com.au/

---

## Technology Stack

### Core Framework & Libraries

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 19.1.1 | UI framework for building component-based interface |
| **React DOM** | 19.1.1 | React rendering for web browsers |
| **TypeScript** | 4.9.5 | Type-safe JavaScript with static typing |
| **React Router DOM** | 7.8.2 | Client-side routing and navigation |

### Build Tools & Development

| Tool | Version | Purpose |
|------|---------|---------|
| **React Scripts** | 5.0.1 | Create React App build toolchain |
| **Tailwind CSS** | 3.4.0 | Utility-first CSS framework |
| **PostCSS** | 8.5.6 | CSS transformation and autoprefixing |
| **Autoprefixer** | 10.4.21 | Automatic CSS vendor prefixes |

### Testing Framework

| Library | Version | Purpose |
|---------|---------|---------|
| **@testing-library/react** | 16.3.0 | React component testing utilities |
| **@testing-library/jest-dom** | 6.8.0 | Custom Jest matchers for DOM |
| **@testing-library/user-event** | 13.5.0 | User interaction simulation |
| **@testing-library/dom** | 10.4.1 | DOM testing utilities |

### Performance & Analytics

- **Web Vitals** (2.1.4) - Core web vitals monitoring

---

## Project Structure

```
serenity-webcrafts-website/
│
├── public/                    # Static assets
│   ├── favicon.ico
│   ├── index.html            # HTML entry point
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json         # PWA manifest
│   └── robots.txt            # SEO crawler instructions
│
├── src/                      # Source code
│   ├── assets/              # Images and media (57 files)
│   │   ├── *.jpeg          # Stock images (31 files)
│   │   ├── *.jpg           # Photo assets (14 files)
│   │   └── *.png           # Graphics (5 files)
│   │
│   ├── components/          # Reusable React components
│   │   ├── Footer.tsx      # Site footer with navigation
│   │   ├── Layout.tsx      # Page layout wrapper
│   │   └── ToastProvider.tsx # Toast notification system
│   │
│   ├── pages/              # Route-based page components
│   │   ├── LandingPage.tsx      # Homepage with hero section
│   │   ├── PackagesPage.tsx     # Service pricing tiers
│   │   ├── QuestionnairePage.tsx # Client onboarding form
│   │   ├── ContactPage.tsx      # Contact form
│   │   ├── AboutPage.tsx        # Company information
│   │   └── UserProfilePage.tsx  # User account page
│   │
│   ├── hooks/              # Custom React hooks (empty - reserved)
│   ├── types/              # TypeScript type definitions (empty - reserved)
│   ├── utils/              # Utility functions (empty - reserved)
│   │
│   ├── App.tsx             # Root application component
│   ├── index.tsx           # Application entry point
│   ├── index.css           # Global styles & Tailwind imports
│   ├── App.test.tsx        # App component tests
│   ├── setupTests.ts       # Test configuration
│   ├── reportWebVitals.ts  # Performance monitoring
│   └── react-app-env.d.ts  # React type declarations
│
├── Stocks/                 # Additional stock images (19 files)
│
├── package.json            # Node dependencies & scripts
├── tsconfig.json           # TypeScript configuration
├── tailwind.config.js      # Tailwind CSS configuration
├── postcss.config.js       # PostCSS configuration
└── README.md              # Project documentation
```

---

## Routing Architecture

The application uses **React Router v7** with the following routes:

| Route | Component | Description |
|-------|-----------|-------------|
| `/` | LandingPage | Homepage with hero, features, and CTA sections |
| `/packages` | PackagesPage | Three-tier pricing packages (Starter/Professional/Enterprise) |
| `/questionnaire` | QuestionnairePage | Multi-step client onboarding questionnaire |
| `/contact` | ContactPage | Contact form for inquiries |
| `/about` | AboutPage | Company information and values |
| `/profile` | UserProfilePage | User account management |

---

## Design System

### Custom Tailwind Theme

**Color Palette:**
```javascript
{
  'serenity-blue': '#2563eb',    // Primary brand color
  'serenity-dark': '#1e293b',    // Dark text and backgrounds
  'serenity-light': '#f8fafc',   // Light backgrounds
}
```

**Typography:**
- Font Family: Inter, system-ui, sans-serif
- Responsive typography with mobile-first breakpoints

### Design Principles

1. **Mobile-First Responsive Design** - All components adapt to mobile, tablet, and desktop
2. **Accessibility** - Semantic HTML and ARIA patterns
3. **Performance Optimized** - Fast loading with optimized images
4. **SEO Best Practices** - Meta tags, semantic structure, robots.txt

---

## Key Features

### 1. **Service Packages**
- Three pricing tiers: Starter ($999), Professional ($2,499), Enterprise ($4,999)
- Feature comparison with visual checkmarks
- Interactive package selection with toast notifications
- Payment integration placeholder (Phase 2)

### 2. **Toast Notification System**
- Custom React Context-based toast provider
- Support for info, success, warning, and error types
- Configurable duration and auto-dismiss
- Accessible and animated

### 3. **Client Questionnaire**
- Multi-step form for gathering project requirements
- Form validation and state management
- Progress tracking
- Data collection for client onboarding

### 4. **Responsive Layout**
- Consistent header and footer across all pages
- Mobile navigation with hamburger menu
- Smooth transitions and hover effects
- Grid-based responsive layouts

### 5. **SEO Optimization**
- Semantic HTML structure
- Meta tags and descriptions
- robots.txt for crawler management
- Performance monitoring with Web Vitals

---

## TypeScript Configuration

**Compiler Options:**
- Target: ES5 for broad browser compatibility
- Module: ESNext with Node resolution
- Strict mode enabled for type safety
- JSX: react-jsx (new JSX transform)
- Source maps and isolated modules

---

## Build Scripts

```json
{
  "start": "react-scripts start",      // Development server (port 3000)
  "build": "react-scripts build",      // Production build
  "test": "react-scripts test",        // Jest test runner
  "eject": "react-scripts eject"       // Eject from CRA (one-way)
}
```

---

## Browser Support

**Production:**
- \>0.2% market share
- Not dead browsers
- Excludes Opera Mini

**Development:**
- Latest Chrome, Firefox, and Safari

---

## Development Status

### ✅ Phase 1: Frontend (Complete)
- React SPA with TypeScript
- Responsive UI components
- Client-side routing
- Toast notification system
- Service package displays
- Contact and questionnaire forms

### 🔄 Phase 2: Backend (Pending)
- Payment integration (Stripe/PayPal)
- Form submission handling
- Database integration
- User authentication
- Admin dashboard
- Email notifications

---

## Performance Metrics

- **Bundle Size**: Optimized with code splitting
- **Web Vitals**: Monitored via reportWebVitals.ts
- **Loading**: Fast initial load with optimized assets
- **Caching**: Service worker ready (PWA manifest included)

---

## Testing Strategy

- **Unit Tests**: Component-level testing with React Testing Library
- **Integration Tests**: User flow testing with user-event simulation
- **Test Setup**: Jest configured via setupTests.ts
- **Coverage**: Test files colocated with components

---

## Asset Management

**Images:**
- 57 images in `src/assets/` (31 JPEG, 14 JPG, 5 PNG)
- 19 additional stock images in `Stocks/` folder
- Optimized for web performance
- Responsive image loading

**Icons:**
- SVG icons inline in components
- Icon library via Heroicons (embedded)
- Custom brand logo

---

## Future Enhancements

1. **Backend API** - Node.js/Express or similar
2. **Database** - PostgreSQL/MongoDB for data persistence
3. **Authentication** - JWT-based user authentication
4. **Payment Gateway** - Stripe/PayPal integration
5. **CMS Integration** - Content management for blog/portfolio
6. **Email Service** - SendGrid/Mailgun for notifications
7. **Analytics** - Google Analytics/Mixpanel integration
8. **A/B Testing** - Conversion optimization experiments

---

## Environment

- **Development**: Local development server with hot reload
- **Production**: Static build deployable to any web host
- **Deployment**: Ready for Netlify, Vercel, AWS S3, or traditional hosting

---

## Documentation Files

- `.NOTES.md` - Project notes and planning
- `README.md` - Standard Create React App documentation
- `instructions_1.md` - Development instructions
- `Report_phase_1.md` - Phase 1 completion report

---

## License & Credits

- Built with Create React App
- Styled with Tailwind CSS
- Icons from Heroicons
- Stock images from various sources

---

**Last Updated**: January 22, 2026  
**Version**: 0.1.0  
**Status**: Phase 1 Complete, Phase 2 Pending
