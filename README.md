# Kutubxona — Library Catalogue

Django + DRF catalogue for a library: searchable books, AI-assisted metadata and
automatically generated cover art, with a JavaScript front-end.

[![Django](https://img.shields.io/badge/Django-REST-092E20?logo=django&logoColor=white)](backend/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](backend/requirements.txt)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](backend/Dockerfile)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Features

- **Catalogue API** — filtering, pagination, slugs and throttling (`catalog/`)
- **Seeding** — three management commands pull real catalogue data:
  - `seed_open_library` — Open Library import
  - `seed_more_open_books` — extended import
  - `seed_uzbek_library` — local Uzbek-language collection
- **Generated covers** — `generate_book_covers` renders a cover for every book
  that has none, so the grid never shows blank tiles
- **AI metadata** — `catalog/ai.py` fills in missing descriptions and subjects
- **Pluggable storage** — `catalog/storage.py` abstracts local vs. remote assets

## Run

```bash
cd backend
cp .env.example .env
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_open_library
python manage.py generate_book_covers
python manage.py runserver
```

Or with Docker:

```bash
docker build -t kutubxona backend/ && docker run -p 8000:8000 --env-file backend/.env kutubxona
```

Front-end lives in `frontend/`; OpenAPI schema is checked in at `openapi.json`.

## License

MIT — see [LICENSE](LICENSE).
