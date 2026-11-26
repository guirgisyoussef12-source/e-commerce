# E-Commerce App

A backend-focused e-commerce app built with Django and PostgreSQL. Users browse products, fill a cart, and pay with Stripe Checkout (test mode). The project runs in Docker behind an Nginx load balancer and is built and tested by GitHub Actions.

## Features

- Sign up, login, logout
- Product list with search, category filter, and pagination
- Cart with stock checks
- Stripe Checkout, confirmed on the success page and by a signed webhook
- Race-safe stock handling (`select_for_update` inside atomic transactions)
- Duplicate-payment protection (unique Stripe session ID per order)
- Order history with payment status (`pending`, `paid`, `failed`, `refunded`)
- Django admin and a `/health/` endpoint

## Tech Stack

| Area | Tools |
| --- | --- |
| Backend | Python 3.12, Django 6, PostgreSQL 15 |
| Payments | Stripe Checkout + webhooks |
| Serving | Gunicorn, WhiteNoise, Nginx (reverse proxy / load balancer) |
| Containers | Docker (multi-stage, non-root user), Docker Compose |
| CI | GitHub Actions: Ruff, tests on PostgreSQL, image pushed to GHCR |

## Architecture

```
Browser ──► Nginx :80 ──► web (Gunicorn) × N ──► PostgreSQL
                │
                └──► /media/ (shared volume)
```

Only Nginx is exposed. The `web` containers are reachable only inside the Docker network, and Nginx spreads requests across all replicas (round-robin). If one replica stops, Nginx sends traffic to the others.

## Quick Start

**1. Create a `.env` file** in the project root (never commit it):

```dotenv
DEBUG=True
SECRET_KEY=put-a-long-random-string-here
ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=choose-a-password

STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

**2. Start the stack:**

```bash
docker compose up -d --build
```

To run several app replicas behind Nginx:

```bash
docker compose up -d --scale web=3
docker compose restart nginx   # lets Nginx pick up the new replicas
```

**3. Create an admin user and open the app:**

```bash
docker compose exec web python manage.py createsuperuser
```

- Store: <http://localhost>
- Admin: <http://localhost/admin/> (add categories and products first)
- Health check: <http://localhost/health/>

## Environment Variables

| Variable | Required | Notes |
| --- | --- | --- |
| `SECRET_KEY` | Yes | Long random value |
| `DEBUG` | No | Defaults to `False` |
| `ALLOWED_HOSTS` | No | Comma-separated. Defaults to `127.0.0.1,localhost` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Yes | PostgreSQL credentials |
| `DB_HOST`, `DB_PORT` | No | Set by Compose in Docker. Default `localhost` / `5432` |
| `STRIPE_PUBLISHABLE_KEY`, `STRIPE_SECRET_KEY` | Yes | Use test keys |
| `STRIPE_WEBHOOK_SECRET` | For webhooks | Printed by `stripe listen` |

## Testing Stripe Locally

```bash
stripe listen --forward-to localhost/stripe/webhook/
```

Put the printed `whsec_...` value in `STRIPE_WEBHOOK_SECRET`, restart `web`, and pay with test card `4242 4242 4242 4242` (any future date, any CVC).

## Tests and Linting

```bash
docker compose exec web python manage.py test                    # in Docker
python manage.py test --settings=ecommerce.test_settings         # no PostgreSQL (SQLite)
pip install -r requirements-dev.txt && ruff check .              # lint
```

## CI Pipeline

`.github/workflows/ci.yml` runs on pushes and pull requests to `main`: **lint** (Ruff) → **test** (PostgreSQL service container) → **build** (Docker image, pushed to GitHub Container Registry on `main`).

## Project Structure

```
accounts/            sign up, login, logout
store/               products, cart, checkout, orders, Stripe webhook
ecommerce/           settings, URLs, WSGI
scripts/             helper shell scripts
nginx.conf           reverse proxy / load balancer config
dockerfile           multi-stage build
docker-compose.yml   web, nginx, db
```

## Known Limitations

- Stripe runs in test mode only.
- Outside Docker, uploaded images are served by Django only when `DEBUG=True`. In Docker, Nginx serves `/media/`.

## Author

Guirgis, a software engineering student focused on DevOps and platform engineering.
[GitHub](https://github.com/guirgisyoussef12-source) · [LinkedIn](https://www.linkedin.com/in/guirgis-youssef-2542ba305)
