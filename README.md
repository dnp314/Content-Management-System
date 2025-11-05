// ...existing code...
# EduMatrix — personal content management / learning project

A compact personal project implementing a learning platform built with Django, Django REST Framework and Channels. It demonstrates content models (courses, modules, content items), a small API, WebSocket chat per course, and simple admin/manage views.

Why this repo exists
- Playground for experimenting with Django (5.x), DRF and Channels.
- Example of combining traditional server-rendered pages and an API + realtime chat.
- Convenience Docker setup to run PostgreSQL, Redis and the app together.

Quick overview
- Core app: [courses](educa/courses) — models, views, templates and API ([courses/models.py](educa/courses/models.py), [courses/views.py](educa/courses/views.py), [courses/api/serializers.py](educa/courses/api/serializers.py)).
- Student-facing flows: [students](educa/students) — registration, enrollments and course views ([students/views.py](educa/students/views.py)).
- Realtime chat: [chat](educa/chat) — consumer, models and templates ([chat/consumers.py](educa/chat/consumers.py), [chat/models.py](educa/chat/models.py)).
- Settings: per-environment configuration under [educa/educa/settings](educa/educa/settings) (base, local, prod).
- Docker/dev: [Dockerfile](Dockerfile) and [docker-compose.yml](docker-compose.yml) start DB/Redis/web/nginx.
- Utility: [wait-for-it.sh](wait-for-it.sh) used in container startup.

Run locally (development)
- With Docker (recommended for parity):
  - docker-compose up --build
  - Site served by nginx at http://localhost (uwsgi behind nginx). Services started: postgres, redis, web, nginx.
- Without Docker:
  - Create virtualenv, install dependencies: pip install -r requirements.txt (or use pyproject).
  - Run migrations and dev server:
    - python manage.py migrate
    - python manage.py runserver --settings=educa.settings.local

Important files
- Entrypoints: [educa/manage.py](educa/manage.py), [main.py](main.py)
- Docker: [Dockerfile](Dockerfile), [docker-compose.yml](docker-compose.yml)
- uWSGI/nginx config: [config/uwsgi/uwsgi.ini](config/uwsgi/uwsgi.ini), [config/nginx/default.conf.template](config/nginx/default.conf.template)
- Settings: [educa/educa/settings/base.py](educa/educa/settings/base.py), [educa/educa/settings/local.py](educa/educa/settings/local.py), [educa/educa/settings/prod.py](educa/educa/settings/prod.py)
- API router: [courses/api/urls.py](educa/courses/api/urls.py)
- WebSocket routing: [chat/routing.py](educa/chat/routing.py)

Developer notes
- DB migrations are present under each app ([courses/migrations](educa/courses/migrations), [chat/migrations](educa/chat/migrations)).
- Caching and channels expect Redis. docker-compose brings one up and production settings point to the container host (see [educa/educa/settings/prod.py](educa/educa/settings/prod.py)).
- The project bundles both template-based UI and DRF viewsets; authentication is mixed (session + basic for API examples).
- Frontend is minimal: template-driven with small JS bits for sorting and chat WebSocket handling.

Quick commands
- Build & start (compose): docker-compose up --build
- Run migrations: docker-compose run --rm web python manage.py migrate --settings=educa.settings.prod
- Create superuser: docker-compose run --rm web python manage.py createsuperuser --settings=educa.settings.local
- Run tests: python manage.py test

Extras
- API example script: [api_examples/enroll_all.py](api_examples/enroll_all.py) shows paginated course listing and enrollment via the API.
- Formsets and dynamic ordering examples are in [courses/forms.py](educa/courses/forms.py) and [courses/fields.py](educa/courses/fields.py).

