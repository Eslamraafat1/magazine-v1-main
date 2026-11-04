<div align="center">

# Magazine CMS (Laravel)

### Laravel 12 + Blade multi-theme CMS front end for a magazine / news and business site

A server-rendered Laravel application with Blade layouts for the public site, an admin panel, and a SaaS admin for multi-tenant sites. I keep it on GitHub as a record of my Laravel and Blade working knowledge alongside my React / Next.js work.

[![Laravel](https://img.shields.io/badge/Laravel-12.18-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![Blade](https://img.shields.io/badge/Blade-templates-F05340?logo=laravel&logoColor=white)](https://laravel.com/docs/blade)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-front_themes-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![jQuery](https://img.shields.io/badge/jQuery-3-0769AD?logo=jquery&logoColor=white)](https://jquery.com)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3_(auth_scaffolding)-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[GitHub](https://github.com/Eslamraafat1)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

</div>

> **No live demo or screenshots.** This is a database-driven Laravel app: rendering any page needs PHP, Composer, a configured database and the front-end assets under `public/assets`, which are git-ignored. There is no static export, so screenshots are not included.

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Blade views and layouts](#blade-views-and-layouts)
- [Routes](#routes)
- [Front-end assets](#front-end-assets)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Author](#author)

## Overview

This repository is a full Laravel 12 application, not a front-end-only project. It is built on top of an existing multi-purpose CMS codebase (an agency / business-site script; the code still contains its `KreativMailer` helper and installer views) that was upgraded to Laravel 12 and extended. Its public side is a collection of Blade themes that cover magazine-style content (articles, blog posts, RSS feeds, tags and categories) as well as service, portfolio, shop and course pages.

What it shows about my skills:

- Reading and working inside a large existing Laravel codebase (180+ controllers, 100+ models, 500+ Blade views).
- Blade layouts, `@yield` / `@section` pages, partials and components, and per-theme layouts.
- Laravel routing, middleware groups, named routes and dynamic permalinks.
- Integrating front-end libraries (Bootstrap, jQuery, Swiper, anime.js, ScrollMagic) into server-rendered templates.

Database migrations dated 2025 add the newer pieces listed under [Features](#features): the sponsor / Google Ads system, extra service fields, page sections, multi-tenancy and the SEO analysis tool.

## Features

### Public site (Blade)

- **Content:** articles and article details, blog list and details with comments, RSS feed pages, tags, categories, and dynamic pages from a page builder.
- **Business pages:** services, portfolio, team, gallery, FAQ, careers, packages, quotes, events and causes (donations), and a contact form.
- **Shop and courses:** product list, cart, coupon, checkout and reviews; course pages with enrollment.
- **Themes:** separate Blade layouts for `default`, `car`, `cleaning`, `construction`, `course`, `ecommerce`, `gym`, `lawyer`, `logistic` and two landing pages.
- **Multilingual:** language switcher route, translation files for 80+ locales including Arabic (`resources/lang/ar`), and RTL stylesheets loaded by the default layout when the language is right-to-left.
- **Free SEO analysis page** (`FreeAnalysisController`): fetches a URL and reports its title, meta description length, meta keywords, robots meta, H1–H6 headings, internal / external and dofollow / nofollow links, and images missing `alt` text.
- **Sponsors and Google Ads:** sponsor banners with desktop and mobile images, scheduling, and Google Ads scripts rendered by placement (`front/components/google-ads.blade.php`, `responsive-sponsor.blade.php`). See [`SPONSOR_SYSTEM_README.md`](SPONSOR_SYSTEM_README.md).
- Cookie consent (spatie/laravel-cookie-consent) and web push subscriptions.

### Admin and SaaS

- **Admin panel** (`routes/admin.php`, `resources/views/admin`): content, menus (menu builder), page builder, home-page sections, languages, roles, users, gateways, sitemap, backups, subscribers, sponsors and the free-analysis settings.
- **SaaS admin** (`routes/saas-admin.php`): create tenants, attach users, change a tenant's domain and delete tenants, using stancl/tenancy with domain-based identification.
- **Payments:** PayPal, Stripe, Paystack, Paytm, Flutterwave, Instamojo, Mollie, Razorpay, Mercado Pago, PayUmoney and offline gateways for packages, products, courses, events and donations.

## Tech stack

| Layer | Tools |
| --- | --- |
| Framework | Laravel 12.18 (PHP 8.2+) |
| Templates | Blade layouts, partials and components |
| Multi-tenancy | stancl/tenancy 3.9 (domain identification) |
| Packages | spatie/laravel-permission, spatie/laravel-medialibrary, spatie/laravel-cookie-consent, astrotomic/laravel-translatable, yajra/laravel-datatables, unisharp/laravel-filemanager, barryvdh/laravel-dompdf, intervention/image, laravel/socialite, PHPMailer |
| Front-end (themes) | Bootstrap, jQuery, Swiper, anime.js, ScrollMagic, Slick, Magnific Popup, Unicons, Font Awesome 7 |
| Build | Vite 6 with `laravel-vite-plugin`; Tailwind CSS 3 and Alpine.js from the Breeze auth scaffolding |
| Tests | PHPUnit 11 (Breeze feature tests) |

## Blade views and layouts

All views live in `resources/views`:

| Folder | What it holds |
| --- | --- |
| `front/` | Public pages (`articles`, `article_details`, `blogs`, `blog-details`, `rss`, `rss-details`, `tags`, `services`, `portfolios`, `contact`, `faq`, `team`, `gallery`, `career`, `events`, `causes`, `packages`, `quote`, `login`, `register` …) |
| `front/<theme>/` | One folder per theme, each with its own `layout.blade.php`, `index.blade.php` and `partials/` (navbar, mega menu, slider, video, parallax, particles …) |
| `front/partials/` | Shared pieces: popups, quote / subscription modals, mobile mega menu, dynamic section templates |
| `front/components/` | Google Ads and responsive sponsor components |
| `admin/` | Admin panel layout and screens |
| `saas-admin/` | SaaS admin login and dashboard |
| `user/` | Customer dashboard |
| `mail/`, `pdf/`, `errors/` | Email templates, PDF invoices and error pages |

Each theme page extends its layout and fills sections, for example `front/default/layout.blade.php` sets `<title>{{$bs->website_title}} @yield('pagename')</title>` and loads the theme CSS / JS.

## Routes

| File | Purpose |
| --- | --- |
| `routes/web.php` | Public site: home and landing pages, dynamic permalinks for services, portfolios, products, courses, blogs, RSS and tags, cart and checkout, payment callbacks, contact, subscribe, language switch, free SEO analysis |
| `routes/admin.php` | Admin panel (≈1,100 lines of routes) |
| `routes/saas-admin.php` | SaaS tenant management |
| `routes/tenant.php` | Tenant-domain routes (JSON endpoints for the tenant's users and products) |
| `routes/console.php` | Artisan console routes |

## Front-end assets

- `public/front/assets/` – theme CSS (`css/theme/demo-seven.min.css`, Swiper, Unicons, Prettify), fonts, images and JS (`libs/`, `helpers/`, `uni-core/`, `app.js`).
- `public/admin/`, `public/admin-asset/` – admin panel assets.
- `resources/css/app.css`, `resources/js/app.js` – Vite entry points.

Some layouts also reference `public/assets/...` and `public/front/rtl/...`; `public/assets` is listed in `.gitignore`, so those files are not in the repository.

## Project structure

```text
.
├── app/
│   ├── Http/Controllers/     # Admin, Front, Payment, User, SaaS and tenant controllers
│   ├── Models/               # Eloquent models
│   ├── Helpers/              # global helpers and section helpers
│   └── Tenancy/              # tenancy bootstrappers and database managers
├── config/                   # app, tenancy, permission, lfm, cookie-consent …
├── database/migrations/      # central and tenant/ migrations
├── public/
│   ├── front/assets/         # public theme assets
│   └── admin/, admin-asset/  # admin assets
├── resources/
│   ├── views/                # Blade: front/, admin/, saas-admin/, user/, mail/, pdf/
│   └── lang/                 # 80+ locales including ar
├── routes/                   # web, admin, saas-admin, tenant, console
└── SPONSOR_SYSTEM_README.md  # notes on the sponsor / Google Ads module
```

## Getting started

**Requirements:** PHP 8.2+, Composer, Node.js and a database (SQLite by default in `.env.example`, or MySQL).

```bash
git clone https://github.com/Eslamraafat1/magazine-v1-main.git
cd magazine-v1-main
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run dev          # Vite
php artisan serve    # http://localhost:8000
```

The front themes expect content in the database (settings, languages, menus) and the git-ignored `public/assets` files, so a fresh install will not render the full public site without that data.

## Author

**Eslam Raafat** – Front-End Developer (React / Next.js / TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
