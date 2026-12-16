# REST Auth — Django REST API with JWT Authentication

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.1-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-3.15-A30000)
![JWT](https://img.shields.io/badge/auth-JWT-000000?logo=jsonwebtokens)
![License](https://img.shields.io/badge/license-MIT-green)

A minimal Django REST Framework API secured with **JSON Web Tokens** (`djangorestframework-simplejwt`).
It exposes a product catalogue and a custom user model, and is a clean starting point for any token-authenticated backend.

## Features

- JWT access + refresh tokens
- Full CRUD on **products** through a DRF `ModelViewSet` and router
- **Custom user model** with phone, address and profile image
- Ready-to-run request collection in [`api.http`](api.http) (VS Code REST Client / JetBrains HTTP Client)

## Endpoints

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/token/` | Obtain an access + refresh token pair |
| `POST` | `/api/token/refresh/` | Refresh an access token |
| `GET` `POST` | `/products/` | List / create products |
| `GET` `PUT` `PATCH` `DELETE` | `/products/{id}/` | Retrieve / update / delete a product |
| — | `/admin/` | Django admin |

## Getting started

```bash
git clone https://github.com/DestinBir/REST_Auth.git
cd REST_Auth
python -m venv env && source env/bin/activate     # Windows: env\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Get a token, then call a protected route:

```bash
curl -X POST http://localhost:8000/api/token/ \
     -H "Content-Type: application/json" \
     -d '{"username": "admin", "password": "<your-password>"}'

curl http://localhost:8000/products/ -H "Authorization: Bearer <access-token>"
```

Set `DJANGO_SECRET_KEY` in your environment before deploying.

## License

[MIT](LICENSE) © Destin Biringanine
