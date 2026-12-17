# Django Practice Submission

Repository with a static hub and three Django projects required by the practice assignment. The Django projects are connected as Git submodules.

## Domains (not assigned yet)

The addresses below use reserved example.com placeholders. Replace them when the production domain is assigned.

- `https://hub.example.com` - submission hub
- `https://log.example.com` - Learning Log
- `https://tasks.example.com` - Task Manager
- `https://blog.example.com` - Blog

## Projects

- `projects/learning_logs/` - Learning Log with private topics and entries.
- `projects/task_manager/` - task manager with owners, due dates, priorities, safe deletion, status toggle, and tests.
- `projects/blog/` - public blog with author-only editing and tests.

Each Django project contains `README.md`, `requirements.txt`, `Dockerfile`, `compose.yaml`, `.env.example`, source files, and migrations.

## Clone With Projects

```bash
git clone --recurse-submodules git@github.com:mongestr/mongestr_hub.git
```

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

## Hub Development

```bash
npm install
npm run dev
npm run build
```

## Production Deploy

Deployment is manual. CI and automatic deployment are not configured.
After assigning the domain, copy `.env.production.example` to `.env.production`,
set unique secret keys and the hostnames, and configure the reverse-proxy network.

```bash
docker compose --env-file .env.production up -d --build
```

## Django Checks

```bash
cd projects/learning_logs && python manage.py check && python manage.py test
cd ../task_manager && python manage.py check && python manage.py test
cd ../blog && python manage.py check && python manage.py test
```
