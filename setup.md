# Project Setup Guide

This guide covers the complete environment setup and troubleshooting steps for running and building the project.

---

## 1. **Prerequisites**

Before starting, ensure you have installed:

- **Node.js** (v18 or above recommended)
- **pnpm** package manager
- **Git**
- **PostgreSQL** (running locally or accessible remotely)
- **NX CLI** (`pnpm add -g nx`)
- **Prisma CLI** (`pnpm exec prisma` will be used)
- **Crowdin CLI** (optional, for translations)

---

## 2. **Clone the repository**

```bash
git clone <your_repo_url>
cd <project_folder>
```

---

## 3. **Install dependencies**

```bash
pnpm install
```

---

## 4. **Setup environment variables**

Create `.env` file in the root directory and configure it according to `.env.example`.  
Ensure PostgreSQL connection credentials are correct.

Example:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/dbname"
```

---

## 5. **Database setup**

Generate Prisma client:

```bash
pnpm prisma:generate
```

Run migrations:

```bash
pnpm prisma:migrate
```

If in development:

```bash
pnpm prisma:migrate:dev
```

---

## 6. **Development**

Run all apps in development mode:

```bash
pnpm dev
```

This runs:

```bash
nx run-many -t serve
```

---

## 7. **Build for production**

```bash
pnpm build
```

This runs:

```bash
nx run-many -t build
```

**Note:** If deploying, ensure that the `dist/apps/` folder contains all required files (including `index.html` if needed for frontend apps).

---

## 8. **Start production server**

```bash
pnpm start
```

This runs:

```bash
node dist/apps/server/main
```

---

## 9. **Linting & Formatting**

Check lint errors:

```bash
pnpm lint
```

Fix lint errors:

```bash
pnpm lint:fix
```

Format code:

```bash
pnpm format:fix
```

---

## 10. **Troubleshooting**

### 10.1 `nx: command not found`

Install NX CLI globally:

```bash
pnpm add -g nx
```

Or run with pnpm:

```bash
pnpm nx <command>
```

### 10.2 PostgreSQL connection issues

- Ensure PostgreSQL service is running.
- Check `.env` credentials.
- Use `psql` to verify connection.

### 10.3 Missing build files on deployment

Ensure frontend build outputs include `index.html` and are correctly served from the server.

---

## 11. **Extra commands**

Extract messages for translation:

```bash
pnpm messages:extract
```

Sync Crowdin translations:

```bash
pnpm crowdin:sync
```

---

**✅ Your project should now run smoothly both in development and production environments.**

## OTHER SETUP NOTES

Reactive Resume Setup Notes

1. Local Development Setup
   Prerequisites:

Docker

Node.js 18+

PNPM

Git

bash

# Clone repository

```
git clone https://github.com/your-fork/Reactive-Resume.git
cd Reactive-Resume

# Initialize Git (if starting fresh)

git init
git remote add origin https://github.com/your-username/your-repo.git

```

PostgreSQL Setup:

bash

```
# Start PostgreSQL container

docker compose -f compose.dev.yml up -d postgres

# Verify connection

docker exec -it reactive-resume-postgres-1 psql -U postgres -c "\l"

# Apply Prisma migrations

pnpm prisma migrate dev --name init


```

Environment Configuration (.env):

bash
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/postgres?schema=public"
STORAGE_TYPE=local
STORAGE_LOCAL_PATH=./storage
First Run:

bash

# Install dependencies

pnpm install

# Start all services

docker compose -f compose.dev.yml up -d

# Build frontend

pnpm build:client && pnpm build:artboard

# Run dev server

pnpm dev 2. Production Setup
PostgreSQL:

bash

# Production-ready PostgreSQL (with persistent volume)

docker run -d \
 --name postgres-prod \
 -e POSTGRES_PASSWORD=your_secure_password \
 -e POSTGRES_USER=resume_user \
 -e POSTGRES_DB=resume_prod \
 -v postgres_data:/var/lib/postgresql/data \
 -p 5432:5432 \
 postgres:16-alpine

# Create application user (inside container)

docker exec -it postgres-prod psql -U postgres -c "
CREATE USER resume_app WITH PASSWORD 'app_password';
GRANT CONNECT ON DATABASE resume_prod TO resume_app;
GRANT USAGE ON SCHEMA public TO resume_app;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO resume_app;
"
Production .env:

bash
DATABASE_URL="postgresql://resume_app:app_password@postgres-prod:5432/resume_prod?schema=public&pool_timeout=30"
NODE_ENV=production
STORAGE_TYPE=s3 # or 'minio' for self-hosted
Docker Deployment:

bash

# Build production image

docker build -t resume-app:prod --target production .

# Run with compose.prod.yml

docker compose -f compose.prod.yml up -d 3. Git Workflow
Branch Strategy:

bash

# Create feature branch

git checkout -b feature/authentication

# Commit changes

git add .
git commit -m "Add JWT authentication"

# Push to remote

git push -u origin feature/authentication
Production Deployment:

bash

# Merge to main

git checkout main
git merge feature/authentication

# Tag release

git tag -a v1.0.0 -m "Production release"
git push origin --tags 4. Troubleshooting Cheatsheet
PostgreSQL Connection Issues:

bash

# Reset permissions

docker exec -it postgres-prod psql -U postgres -c "
ALTER USER resume_app WITH SUPERUSER;
"

# Verify tables

docker exec -it postgres-prod psql -U resume_app -d resume_prod -c "\dt"
Prisma Migration Problems:

bash

# Full reset (destructive!)

pnpm prisma migrate reset --force

# Generate fresh migration

pnpm prisma migrate dev --name fix_relations
Storage Issues:

bash

# Fix local storage permissions

chmod -R 777 ./storage

# Verify MinIO connection

curl http://minio:9000/minio/health/live
Key Notes:
Local vs Production Differences:

Local uses postgres superuser, production uses limited-privilege users

Production requires SSL (?sslmode=require)

Local storage vs S3/MinIO in production

Git Best Practices:

Never commit .env files

Use pnpm lockfile (pnpm-lock.yaml)

Keep migrations in version control

Maintenance:

bash

# Backup database

docker exec -t postgres-prod pg_dump -U resume_app resume_prod > backup.sql

# Restore

cat backup.sql | docker exec -i postgres-prod psql -U resume_app resume_prod
This covers the complete workflow from local setup to production deployment with proper security practices. Would you like me to elaborate on any specific section?

# Docker Setup Guide for Reactive Resume

## Table of Contents

- [Prerequisites](#prerequisites)
- [Development Setup](#development-setup)
- [Production Setup](#production-setup)
- [Key Commands](#key-commands)
- [Troubleshooting](#troubleshooting)

---

## 1. Prerequisites

Ensure these are installed:

```bash
# Verify installations
docker --version            # Docker 20.10+
docker compose version      # Docker Compose v2.4+
pnpm --version              # PNPM 8+
git --version
```

---

## 2. Development Setup

### A. Clone and Configure

```bash
git clone https://github.com/your-fork/Reactive-Resume.git
cd Reactive-Resume
```

### B. Start Services

```bash
# Launch PostgreSQL, MinIO, and Chrome
docker compose -f compose.dev.yml up -d postgres minio chrome

# Verify running containers
docker compose ps
```

### C. Configure Environment

Create `.env`:

```bash
cat > .env <<EOL
# Database
DATABASE_URL="postgresql://postgres:postgres@postgres:5432/postgres?schema=public"

# Storage (MinIO)
STORAGE_TYPE=minio
STORAGE_ENDPOINT=minio
STORAGE_PORT=9000
STORAGE_ACCESS_KEY=minioadmin
STORAGE_SECRET_KEY=minioadmin

# Chrome
CHROME_URL=ws://chrome:3000
EOL
```

### D. Build and Run

```bash
# Install dependencies
pnpm install

# Apply database migrations
pnpm prisma migrate dev --name init

# Start the app
docker compose -f compose.dev.yml up -d app
```

---

## 3. Production Setup

### A. Build Production Image

```bash
docker build -t reactive-resume:prod --target production .
```

### B. Production docker-compose.yml

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pg_data:/var/lib/postgresql/data
    restart: unless-stopped

  app:
    image: reactive-resume:prod
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://postgres:${DB_PASSWORD}@postgres:5432/postgres
      NODE_ENV: production
    depends_on:
      - postgres

volumes:
  pg_data:
```

### C. Deploy

```bash
# Set secrets in .env.production
echo "DB_PASSWORD=your_secure_password" > .env.production

# Launch
docker compose --env-file .env.production up -d
```

---

## 4. Key Commands

| Task              | Command                                    |
| ----------------- | ------------------------------------------ |
| Start services    | `docker compose -f compose.dev.yml up -d`  |
| Stop services     | `docker compose down`                      |
| View logs         | `docker compose logs -f app`               |
| Rebuild images    | `docker compose build`                     |
| Enter container   | `docker exec -it reactive-resume-app-1 sh` |
| Prune unused data | `docker system prune`                      |

---

## 5. Troubleshooting

### A. Permission Issues

```bash
# Reset PostgreSQL permissions
docker exec -it reactive-resume-postgres-1 psql -U postgres -c "
  ALTER USER postgres WITH SUPERUSER;
"
```

### B. Port Conflicts

```bash
# Find conflicting process
sudo lsof -i :3000

# Kill process (if needed)
kill -9 <PID>
```

### C. Clean Reset

```bash
# Full wipe (careful!)
docker compose down -v
rm -rf node_modules .cache
```

---

## Notes:

- **Development:** Uses bind mounts for live code reloading.
- **Production:** Uses optimized multi-stage builds.
- **Security:** Always use `.env` files for secrets (add to `.gitignore`).

---

## Conversion to PDF

```bash
# Save as setup-docker.md, then:
pandoc setup-docker.md -o Docker_Setup_Guide.pdf \
  --pdf-engine=xelatex \
  -V geometry:margin=1in
```
