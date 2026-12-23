<div align="center">

<img src="assets/readme-banner.svg" alt="Trivalia — travel photography studio and e-commerce platform" width="100%"/>

<p><em>A travel-photography studio storefront: curated albums, custom photo plans and Stripe Checkout on Laravel 10.</em></p>

<p>
  <img src="https://img.shields.io/badge/PHP-8.1%2B-E3B341?style=flat-square&logo=php&logoColor=0D0D12&labelColor=0D0D12" alt="PHP 8.1+"/>
  <img src="https://img.shields.io/badge/Laravel-10-E3B341?style=flat-square&logo=laravel&logoColor=0D0D12&labelColor=0D0D12" alt="Laravel 10"/>
  <img src="https://img.shields.io/badge/Stripe-Checkout-0D0D12?style=flat-square&logo=stripe&logoColor=E3B341&labelColor=0D0D12" alt="Stripe Checkout"/>
  <img src="https://img.shields.io/badge/MySQL-Eloquent-0D0D12?style=flat-square&logo=mysql&logoColor=E3B341&labelColor=0D0D12" alt="MySQL · Eloquent"/>
  <img src="https://img.shields.io/badge/Frontend-Blade%20%2B%20Bootstrap%205-0D0D12?style=flat-square&logo=bootstrap&logoColor=E3B341&labelColor=0D0D12" alt="Blade + Bootstrap 5"/>
  <img src="https://img.shields.io/badge/License-MIT-E3B341?style=flat-square&labelColor=0D0D12" alt="MIT License"/>
</p>

**Laravel 10 · PHP 8.1+ · Stripe Checkout · Breeze / Fortify auth · Blade & Bootstrap 5**

[Overview](#sec-overview) · [Features](#sec-features) · [Architecture](#sec-arch) · [Getting started](#sec-start) · [Configuration](#sec-config) · [Screenshots](#sec-shots) · [Project layout](#sec-tree) · [Known limits](#sec-limits)

</div>

<a id="sec-overview"></a>
## 📷 What is Trivalia?

**Trivalia** is the web platform of a travel-photography studio: a place to showcase landscapes from around the world and sell access to curated albums, custom photography and tiered plans through **Stripe Checkout**.

Built on **Laravel 10** with **Eloquent ORM** and **MySQL**, it pairs Blade templates styled with **Bootstrap 5** (a locally bundled Grayscale theme in `public/import/`) for the storefront and catalog with **Laravel Breeze / Fortify** authentication scaffolding for accounts, profiles and session security.

> 💡 **Project origin.** Trivalia is a team e-commerce project (`StaiLee`, `Dre!C`, `Kaan`, `raphael`, `lucas`), independent from StaiLee's security tooling. It is kept here as a full-stack web reference.

---

<a id="sec-features"></a>
## ✨ Features (mapped to the code)

| Capability | What is actually implemented | Where |
|:---|:---|:---|
| **Storefront pages** | Homepage with hero, about, projects and contact sections, plus filterable photo album and static plan comparison page | `/`, `/album`, `/subscription` — `resources/views/homepage.blade.php`, `album.blade.php`, `subscription.blade.php` |
| **Photo catalog** | Lists all `Product` rows from MySQL in cards with image, description and a **Buy** button wired to Stripe | `GET /photos` (`ProductController@photos`), `GET /products` — `resources/views/photos.blade.php` |
| **Product CRUD** | Full resource routes for products (`name`, `price` numeric, optional `image_url` and `description`) with validation and flash messages | `ProductController`, `resources/views/products/*` |
| **Posts CRUD** | Blog/journal-style posts with `title` (max 255 chars) and `body` | `PostController`, `routes/web.php` (`/posts`), `resources/views/posts/*` |
| **Stripe Checkout** | Creates a Stripe Checkout Session (`mode: 'payment'`, `currency: 'USD'`, `payment_method_types: ['link', 'card']`, promotion codes enabled) and redirects to Stripe's hosted page | `StripePaymentController@stripeCheckout` — `stripe/stripe-php` `^13.10` |
| **Payment return** | Retrieves the Checkout Session by `session_id`, logs it, then redirects to the product detail page with a success flash | `stripeCheckoutSuccess` — `GET /stripe/{product}/checkout/success` |
| **3 seeded plans** | **Collibri** ($10), **Toucan** ($25, adds 1 custom photo/month + premium album) and **Eagle** ($50, adds discussion channel + excursions with the team) | `database/seeders/ProductsTableSeeder.php` |
| **User authentication** | Registration, login, password reset, email verification routes, profile update/deletion; Fortify config also enables **2FA** (with confirmation) and profile/password updates | `routes/auth.php`, `app/Http/Controllers/Auth/*`, `app/Actions/Fortify/*`, `config/fortify.php` |
| **Custom Artisan command** | `make:view {view}` scaffolds a Blade view path under `resources/views/` (see caveat in [Known limits](#sec-limits)) | `app/Console/Commands/MakeViewCommand.php` |

### Three plan tiers at a glance (from `ProductsTableSeeder`)

| Plan | Price (USD) | Included perks in the database |
|:---|:---:|:---|
| **Collibri** | **$10** | Complete photo album · monthly exclusives · access to previews |
| **Toucan** | **$25** | Everything in Collibri + 1 custom photo per month + premium photo album |
| **Eagle** | **$50** | Everything in Toucan + Trivalia discussion channel + participation in excursions with the photographers |

---

<a id="sec-arch"></a>
## 🗺️ Architecture & purchase flow

<div align="center"><img src="assets/readme-pipeline.svg" alt="Trivalia architecture: Blade storefront, Laravel controllers, Stripe Checkout, MySQL and auth" width="100%"/></div>

### What happens during a checkout

1. **Entry from Blade views** — the `/photos` catalog (`photos.blade.php`) and product detail view (`products/show.blade.php`) link to `route('stripe.checkout', ['product' => $product->id])`.
2. **Session creation (`stripeCheckout`)** — `StripePaymentController` builds a `\Stripe\StripeClient(env('STRIPE_SECRET'))`, instantiates `ProductController` to read price and name, and creates a Checkout Session:
   - `unit_amount` = `100 * showPrice($product)` (dollars converted to cents), `currency: 'USD'`, `quantity: 1`
   - `success_url` = `/stripe/{product}/checkout/success?session_id={CHECKOUT_SESSION_ID}`
   - The user is redirected to `$response['url']` (Stripe's hosted page).
3. **Return (`stripeCheckoutSuccess`)** — Stripe redirects the browser back with `session_id`. The controller calls `$stripe->checkout->sessions->retrieve($request->session_id)`, writes the session to the Laravel log (`info($session)`), and redirects to `products.show` with flash `Payment successful.`.
4. **Persistence & seeding** — Eloquent models `Product`, `Post` and `User` sit on MySQL (`products` uses `price DECIMAL(8,2)`, `image_url` string and `description` text). `php artisan migrate --seed` runs `DatabaseSeeder`, which calls `ProductsTableSeeder` to insert the three tiers above.

> **Note on "subscriptions":** `/subscription` presents the three tiers visually, and their descriptions describe recurring perks, but the Stripe session is created in **`mode: 'payment'`** (one-time payment per checkout), not Stripe Billing `subscription` mode.

### Tech stack notes

- **Backend:** PHP `^8.1`, `laravel/framework` `^10.10`, `stripe/stripe-php` `^13.10`, `guzzlehttp/guzzle` `^7.2`.
- **Auth:** `laravel/breeze` `^1.28` routes/controllers (Blade auth views in `resources/views/auth/`), plus `laravel/jetstream` `^4.2` and `laravel/fortify` `^1.20` packages present in `composer.json` (`FortifyServiceProvider` and Fortify actions in `app/Actions/Fortify/`), and `laravel/sanctum` `^3.2` (`/api/user` guarded by `auth:sanctum`).
- **Frontend tooling:** Vite 5 (`npm run dev` / `npm run build`), Tailwind CSS 3 (used by the Breeze dashboard/profile Blade layout and React/Inertia components in `resources/js/`), Bootstrap 5 for the public Blade pages. `inertiajs/inertia-laravel` and `@inertiajs/react` are installed as part of the Breeze React scaffold, while the public storefront and CRUD pages return classic Blade views.

---

<a id="sec-start"></a>
## 🚀 Installation & usage

> The steps below come from `composer.json`, `package.json`, `.env.example` and Laravel's standard Artisan commands. They were audited statically — no dependency install, build or test suite was executed as part of this README refresh.

**Prerequisites:** PHP ≥ 8.1 with standard Laravel extensions, Composer, Node.js + npm, and a running **MySQL** server (default in `.env.example`).

```bash
# 1. PHP dependencies (Jetstream, Breeze and Stripe SDK are already in composer.json)
composer install

# 2. Environment file + application key
cp .env.example .env
php artisan key:generate

# 3. Frontend assets (Vite)
npm install
npm run build

# 4. Edit .env: DB_DATABASE, DB_USERNAME, DB_PASSWORD and STRIPE_SECRET (see table below)
#    Then create an empty MySQL database matching DB_DATABASE, and run:
php artisan migrate --seed

# 5. Start the local server (http://127.0.0.1:8000 by default)
php artisan serve
```

For frontend development with hot reload, run `npm run dev` (Vite dev server) alongside `php artisan serve`.

### Custom Artisan command

```bash
php artisan make:view products.banner   # targets resources/views/products/banner.blade.php
```

### Running the test suite

The repo uses **Pest 2** (`pestphp/pest` + `pest-plugin-laravel` in `require-dev`) with Feature tests under `tests/Feature/Auth/` and `tests/Feature/ProfileTest.php`:

```bash
./vendor/bin/pest
# or
php artisan test
```

Before running tests, check `phpunit.xml`: the SQLite `:memory:` overrides are commented out, so tests use your configured database connection unless you uncomment those lines or set test DB env vars.

---

<a id="sec-config"></a>
## ⚙️ Configuration — environment variables

All values below are the defaults from `.env.example`.

| Variable | Default in `.env.example` | Purpose |
|:---|:---|:---|
| `APP_NAME` / `APP_URL` | `Laravel` / `http://localhost` | App name and base URL (used by `route()` helpers, including Stripe `success_url`) |
| `APP_ENV` / `APP_DEBUG` | `local` / `true` | Environment mode and debug output |
| `APP_KEY` | *(empty — run `php artisan key:generate`)* | Laravel encryption key |
| `DB_CONNECTION` / `DB_HOST` / `DB_PORT` | `mysql` / `127.0.0.1` / `3306` | Database driver and server |
| `DB_DATABASE` | `trivalia_app` | Database name to create before migrating |
| `DB_USERNAME` / `DB_PASSWORD` | `root` / *(empty)* | Database credentials |
| `STRIPE_SECRET` | *(empty — set your secret key, use test mode locally)* | **Directly read via `env('STRIPE_SECRET')`** in `StripePaymentController` to create/retrieve Checkout Sessions |
| `STRIPE_KEY` | *(empty)* | Publishable key placeholder present in `.env.example` (not read directly by the PHP controllers) |
| `SESSION_DRIVER` / `SESSION_LIFETIME` | `file` / `120` | Session storage and lifetime (minutes) |
| `CACHE_DRIVER` / `QUEUE_CONNECTION` | `file` / `sync` | Cache and queue drivers |
| `MAIL_MAILER` / `MAIL_HOST` / `MAIL_PORT` | `smtp` / `mailpit` / `1025` | Outgoing mail (verification, password reset). Without Mailpit running, adjust mail settings |

Never commit a filled `.env` file; keep Stripe keys in `0600`-style local secrets handling and prefer Stripe **test-mode keys** during development.

---

<a id="sec-shots"></a>
## 🖼️ Screenshot

<div align="center">
  <img src="https://github.com/StaiLee/Trivalia/assets/102300908/ea941983-ca7f-4dda-90a9-4a160e6e7614" alt="Trivalia homepage preview" width="100%"/>
</div>

The original hand-drawn identity banner is also kept untouched in the repository at `assets/banner.svg`, and the theme photography bundled with the project lives in `public/import/assets/pic/img/`.

---

<a id="sec-tree"></a>
## 📂 Project structure

```text
Trivalia/
├── app/
│   ├── Actions/Fortify/             # Fortify user creation, password & profile actions
│   ├── Console/Commands/            # MakeViewCommand.php (make:view {view})
│   ├── Http/
│   │   ├── Controllers/             # Product, Post, Profile, StripePayment + Auth/*
│   │   ├── Middleware/              # HandleInertiaRequests, VerifyCsrfToken, Authenticate...
│   │   └── Requests/                # Auth/LoginRequest, ProfileUpdateRequest
│   ├── Models/                      # User.php (HasApiTokens), Product.php, Post.php
│   └── Providers/                   # FortifyServiceProvider, RouteServiceProvider, Auth...
├── bootstrap/                       # Laravel bootstrap & app.php
├── config/                          # app, auth, fortify, sanctum, database, services...
├── database/
│   ├── factories/                   # UserFactory.php
│   ├── migrations/                  # users, 2FA columns, Sanctum tokens, posts, products
│   └── seeders/                     # DatabaseSeeder.php, ProductsTableSeeder.php
├── jetstream/                       # Separate Laravel 11 skeleton (not the main app — see below)
├── public/
│   ├── import/                      # Grayscale theme assets: css/, scss/, js/, pic/img/, favicons
│   └── index.php                    # HTTP front controller
├── resources/
│   ├── js/                          # Breeze React/Inertia Pages, Components, Layouts
│   └── views/                       # homepage, album, subscription, photos, products/, posts/, auth/
├── routes/                          # web.php, auth.php, api.php, console.php
├── storage/                         # Logs, framework cache/sessions, app storage
├── tests/                           # Pest.php, Feature/ (Auth, Profile) & Unit tests
├── artisan                          # Laravel CLI entry point
├── composer.json                    # PHP ^8.1, Laravel ^10.10, stripe-php ^13.10
├── package.json                     # Vite 5 scripts: dev, build
└── phpunit.xml                      # Unit & Feature suites
```

> 📁 **About the root `jetstream/` folder:** it is a standalone Laravel **11** (`php ^8.2`, `laravel/framework ^11.0`) skeleton scaffold committed alongside the main Laravel **10** app. Run `composer` and `php artisan` from the **repository root**, not from `jetstream/`.

---

<a id="sec-limits"></a>
## 🛡️ Known limitations (honest static audit)

These points come straight from reading the source — none of them are guessed:

1. **Confirmation relies on `success_url`, with no Stripe webhook.** `stripeCheckoutSuccess` retrieves the session and shows `Payment successful.` without checking `payment_status` and without a server-to-server `checkout.session.completed` webhook. Do not use this redirect alone to unlock paid digital goods in production.
2. **Product name bug in Stripe line items.** `ProductController::showName($id)` returns `$product->price` instead of `$product->name`. The charged `unit_amount` uses `showPrice()` (correct price), but the product label sent to Stripe receives the numeric price.
3. **CRUD write routes lack `auth` middleware.** In `routes/web.php`, `POST /products`, `PUT /products/{product}`, `DELETE /products/{product}` (and the `/posts` equivalents, plus `/create` and `/edit` forms) have **no `auth` middleware** — only `/dashboard` and `/profile` are protected. Add `Route::middleware('auth')` (and admin authorization) before exposing the app publicly.
4. **One-time payment mode for "plans".** Checkout sessions use `mode: 'payment'`, so no recurring subscription is created in Stripe Billing, and no local subscription/entitlement table is linked to `User`.
5. **`make:view` writes the file path into the file.** `MakeViewCommand` calls `File::put($path, $path)`, so the generated `.blade.php` contains its own path string rather than an empty or starter template.
6. **External assets and images.** Blade pages load some Bootstrap bundles, Font Awesome and Google Fonts from CDNs, and catalog seed images point to `images.pexels.com` — an internet connection is needed for those to render identically to production.

### License

Distributed under the **MIT License** — see [`LICENSE`](LICENSE). Theme assets and photos belong to their respective authors.

---

<div align="center">
  <sub><strong>StaiLee</strong> · <strong>Trivalia</strong> — travel photography, crafted with Laravel &amp; Stripe</sub>
</div>
