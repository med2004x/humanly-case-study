# Humanly – Skill Exchange Marketplace Case Study

## Overview

Humanly is a production‑ready skill exchange marketplace where users can list skills they offer or seek and coordinate trades. It is built with a Django REST back‑end and a Nuxt 3 front‑end, optimized for SEO and Google AdSense. The platform provides a full stack for user authentication, skill discovery, messaging, and listing management, with a strong focus on responsiveness, accessibility, and monetization.

## Role and Contributions

- Led the system design and full‑stack development of the platform.
- Developed Django REST APIs for authentication, listing management, messaging, and user profiles.
- Built the Nuxt 3 front‑end with TailwindCSS and Pinia store, implementing responsive UI, SEO meta tags, and service workers.
- Integrated Google AdSense and ensured compliance with ad placement and content policies.
- Deployed the application using Docker Compose with Nginx and Gunicorn for production readiness.

## Architecture

| Layer | Description |
| --- | --- |
| **API (Django REST)** | Provides RESTful endpoints for authentication (JWT-based), users, skills, listings, messaging, and search. Enforces permissions and uses Django ORM with MySQL. |
| **Front‑end (Nuxt 3)** | Single‑page app using Nuxt 3, TailwindCSS, and Pinia. Implements server‑side rendering (SSR) for SEO. Uses dynamic routing and head meta tags for each listing. |
| **Messaging** | Real‑time messaging uses Django Channels and Redis pub/sub to deliver direct messages between users. |
| **Background Jobs** | Celery workers handle notifications, email dispatch, and periodic tasks like cleaning expired listings. |
| **Deployment** | Docker Compose orchestrates services (Django app, Nuxt front‑end, MySQL, Redis, Nginx, Gunicorn). GitHub Actions automate build/test/deploy pipeline. |

### Key Features

- **Authentication & Profiles**: Secure user registration, email verification, JWT login, and profile management.
- **Skill Listings**: Users can create, edit, and search skill listings with categories, descriptions, pricing, and availability.
- **Messaging**: Built‑in inbox and real‑time chat enabling users to discuss trades and confirm details.
- **SEO & AdSense**: SSR and meta tags for SEO; AdSense components with safe ad slot placement and guidelines for original content and site readiness.
- **Responsive Design**: Mobile‑first design with TailwindCSS ensures accessibility on all devices.
- **Admin & Moderation**: Admin dashboard for managing users, listings, and site content; moderation tools to flag inappropriate content.
- **Security**: Enforces CSRF protection, CORS policies, strong password validation, SQL injection and XSS mitigation, secure headers.

### Lessons Learned

- Decoupling front‑end and API facilitates independent development and scaling.
- SSR in Nuxt 3 with proper meta tags significantly improves SEO for marketplace listings.
- AdSense requires original content and well‑structured pages; early planning avoids rework.
- Real‑time messaging using Channels + Redis requires careful tuning for connection scaling.
