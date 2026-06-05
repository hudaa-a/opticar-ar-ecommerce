# OpticAR

Premium eyewear e-commerce platform with **Augmented Reality try-on**, built for the Moroccan market (MAD pricing, French/English).

![Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=flat-square&logo=typescript)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase)
![Three.js](https://img.shields.io/badge/Three.js-R3F-black?style=flat-square&logo=threedotjs)

---

## Overview

OpticAR is a full-stack eyewear storefront where customers browse catalog, try glasses in AR via webcam, and place orders. Admins manage products, stock, orders (Kanban), and analytics through a secured dashboard.

**Live demo:** _Coming soon_  
**Admin:** Hidden path (configured via environment variables)

---

## Features

### Customer
- Product catalog with search, filters, and stock visibility
- Product detail pages with 3D preview
- **AR virtual try-on** (MediaPipe face tracking + Three.js GLB models)
- Cart, wishlist, checkout flow
- Bilingual UI (French / English) via `next-intl`

### Admin dashboard
- Secure login (Supabase Auth) on a secret URL path
- Product CRUD, stock management
- AR calibration editor per product
- Catalog 3D preview editor
- Orders Kanban: *En attente → Confirmée → Livrée → Facturée* (cancellation at any step)
- Revenue analytics (Recharts)

---

## Tech stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Database & Auth | Supabase (PostgreSQL, RLS) |
| State | Zustand |
| AR / 3D | Three.js, React Three Fiber, MediaPipe |
| i18n | next-intl |
| Charts | Recharts |

---

## Project structure
