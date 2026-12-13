# Jewelry E-commerce Backend

A Django REST API prototype for a jewelry storefront, covering users, product catalogue data, orders, and payment records.

## Features

- Product and category APIs with search, filtering, and ordering.
- Product review endpoints with authenticated submissions.
- User registration, profile, and JWT authentication endpoints.
- Order, shipping-method, and payment API routes.
- SQLite configuration for local development.

## Technology

- Python and Django
- Django REST Framework
- Simple JWT
- `django-filter`
- SQLite

## Requirements

- Python 3.10 or newer

This repository does not currently include a dependency manifest. Install the packages used by the project:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install Django djangorestframework djangorestframework-simplejwt django-filter django-cors-headers Pillow
```

## Setup and usage

From the repository root, initialize the local database and start Django:

```powershell
python manage.py migrate
python manage.py runserver
```

The API is available at `http://127.0.0.1:8000`. Main route groups are `/api/auth/`, `/api/products/`, `/api/orders/`, and `/api/payments/`; the Django admin is at `/admin/`.

## Security

The checked-in settings are for development and include a placeholder Django secret key with debug mode enabled. Replace the placeholder with a unique secret key, disable debug mode, and restrict allowed hosts before any deployment. Do not use real payment credentials or customer data with this prototype.
