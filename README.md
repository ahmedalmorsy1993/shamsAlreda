# Shams Alreda storefront

Front end for مؤسسة شمس الرضا التجارية (Shams Alreda Trading), built with React 18, TypeScript and Vite.

The public side is the company site: home, services, about, contact and the product catalogue. The customer side adds sign-in, a cart and an order history.

## Stack

- **React Router** for the public and account routes (`src/routes`)
- **Zustand** for cart and auth state
- **react-hook-form** with **yup** for form validation
- **i18next** with Arabic and English, including the language switcher in the navbar
- **Tailwind CSS** for layout, **framer-motion** for transitions
- **axios** against the API base URL in `src/config`

## Running it

```bash
cp .env.example .env
npm install
npm run dev
```

`BUILD_PATH` in `.env` sets the build output directory.

```bash
npm run build
npm run lint
```

## Status

Front end only. It expects the API to run separately, so the product and order screens need a backend to be useful.
