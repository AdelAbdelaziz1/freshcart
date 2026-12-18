# FreshCart

A grocery e-commerce storefront built with the Next.js App Router: product, category and brand pages, search, wishlist, cart, checkout, order history and account settings, with credential sign-in and password reset.

**Live demo:** https://e-commerce-adelabdelaziz1.vercel.app/

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, shadcn/ui on Radix, Redux Toolkit, react-hook-form, NextAuth.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Environment variables

Set these in `.env.local`:

```bash
BASE_URL=             # API base URL used by the server components and actions
NEXT_PUBLIC_BASE_URL= # fallback used when BASE_URL is not set
NEXTAUTH_SECRET=      # required by NextAuth to sign sessions
NEXTAUTH_URL=         # set this in production
```

Product data comes from the Route Academy API at https://ecommerce.routemisr.com, which is also the host allowed for remote images in `next.config.ts`.
