# Simple Notes App

A simple notes app built with React and Django, containerized with Docker Compose.

## Services

| Service | Description | Port |
|---|---|---|
| `nginx-proxy` | Nginx reverse proxy | 80 |
| `django-backend` | Django app served by Gunicorn | 8000 |
| `mysql-db` | MySQL database | 3306 |

## Requirements

- Git
- Docker with Docker Compose

Nginx, Python and MySQL run in containers, so you don't need to install them on your machine.

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/rumman99/django-notes-app-dockerized.git
   cd django-notes-app-dockerized
   ```

2. Create a `.env` file in the project root or use from this project .env file. Use the variable names that `settings.py` reads, for example:

   ```env
   DB_NAME=notes_db
   DB_USER=root
   DB_PASSWORD=root
   DB_HOST=mysql-db
   DB_PORT=3306
   ```

3. Build and start the containers:

   ```bash
   docker compose up -d --build
   ```

4. Open http://localhost:8000/

Database migrations run automatically when the backend starts.

## Public images
customized Ngnix and Django Backend Images are stored in this projects GitHub Container Registry. Log in with a personal access token (classic) that has `write:packages`, then build and push:
