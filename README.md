# StackGuard Frontend Assigment 

## Project Overview

This frontend implements the following flow required by the task:

1. **Sign-In / Sign-Up (Public route)**

   * Single public page where the user can toggle between Sign-In and Sign-Up.
   * Input validation (email format, password strength, required fields).
2. **Configuration (Protected route)**

   * After authentication users are redirected to a configuration page that requires entering a configuration key (string length between **100 and 1000 characters**).
   * The configuration page is a protected route — users cannot access the Dashboard until they provide a valid configuration key.
3. **Dashboard (Private route)**

   * Basic dashboard page that displays a `Dashboard Page` heading. Accessible only after both authentication and providing the configuration key.

Design reference: [https://www.figma.com/design/ZaJtOkR5AQxfic3cNhgCjN/Untitled?node-id=0-1&t=hghlYCOrIqMnRGCm-1](https://www.figma.com/design/ZaJtOkR5AQxfic3cNhgCjN/Untitled?node-id=0-1&t=hghlYCOrIqMnRGCm-1)

## Features

* Toggle-able Sign-In / Sign-Up UI (client-side validation)
* Protected routing for Configuration & Dashboard pages
* Configuration key validation (100–1000 characters)
* Simple stateless mock authentication (example provided; swap for real auth back-end easily)
* Clean component structure and sample usage of a component library (suggested: `shadcn/ui` or `Ant Design`)
* Instructions for deployment to Vercel and pushing to GitHub


## Tech Stack (suggested)

* React (Vite or Create React App) or Next.js
* React Router (for CRA/Vite) or Next.js built-in routing
* Optional: `shadcn/ui` or `antd` for components
* Tailwind CSS for quick styling (optional)

## Validation Rules

* **Email**: must be a valid email format.
* **Password**: minimum 8 characters; should include letters and numbers (you can add stronger rules if required).
* **Configuration Key**: must be a string with **length between 100 and 1000 characters**. Block navigation to Dashboard if not valid.

Client-side validation feedback should be visible and user-friendly (inline errors, disabled submit buttons when invalid).


## Quick Start
1. **Install**

```bash
npm install
```

2. **Run (development)**

```bash
npm run dev
```


## Routing & Auth Flow (implementation notes)

* Public route: `/auth` (Sign-In / Sign-Up toggle)
* Protected route: `/config` (Configuration page)
* Private route: `/dashboard` (only accessible when auth + valid config key exist)


## Suggested Folder Structure

```
stackguard-frontend/
├─ public/
├─ src/
│  ├─ components/        # Reusable UI components (Inputs, Buttons, Form validators)
│  ├─ pages/
│  │  ├─ Auth/           # SignInSignUp component + subcomponents
│  │  ├─ Config/         # Configuration page and form
│  │  └─ Dashboard/      # Dashboard page
│  ├─ routes/            # Route guards and route definitions (if using react-router)
│  ├─ context/           # Auth and Config context providers
│  ├─ utils/             # helpers and validators
│  ├─ styles/            # global CSS / tailwind
│  └─ main.jsx
├─ .env.local
├─ package.json
└─ README.md
```


## UX Enhancements (Nice-to-Have)

* Provide inline field hints and instant validation feedback.
* Display a progress indicator during authentication and redirection.
* Preserve the “keep me signed in” preference with a transparent expiry policy.
* Utilize a component library like shadcn/ui or antd to achieve a polished, professional look for forms.
* Add a copy-to-clipboard option for the configuration key preview (if needed).
