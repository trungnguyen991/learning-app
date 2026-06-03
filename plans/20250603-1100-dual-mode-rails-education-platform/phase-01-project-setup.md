---
title: "Phase 1: Project Setup"
description: "Initialize Rails app, Docker, Docker Compose, and Sprockets asset pipeline"
status: pending
priority: P1
effort: 3h
dependencies: []
created: 2026-06-03
---

# Phase 1: Project Setup

## Context Links

- [Brainstorm Report](../brainstorm-dual-mode-rails-education-platform.md)
- [Plan Overview](./plan.md)

## Overview

| Field | Value |
|-------|-------|
| **Priority** | P1 |
| **Status** | pending |
| **Effort** | 3h |
| **Description** | Initialize a new Rails application with full-stack mode (not API-only), configure Docker and Docker Compose with MySQL, and set up Sprockets as the asset pipeline. This is the foundation for all subsequent phases. |

## Key Insights

- **Full Rails, not API-only**: ActiveAdmin requires session middleware, flash messages, and asset pipeline — all absent in API-only mode. The overhead is negligible.
- **Sprockets over Propshaft**: ActiveAdmin is incompatible with Propshaft (Rails 8 default). Must explicitly choose Sprockets during `rails new` or switch after creation.
- **Docker multi-service setup**: Rails app + MySQL + (optional Redis) must communicate within a Docker network. Use `db:prepare` in entrypoint for idempotent DB initialization.
- **Entrypoint script**: Custom `bin/docker-entrypoint` waits for MySQL to be ready before running migrations/seeds.

## Requirements

### Functional Requirements
- Rails app boots successfully in Docker
- MySQL 8 container connects and accepts connections
- Asset pipeline (Sprockets) compiles ActiveAdmin assets
- `docker-compose up` starts the full stack

### Non-Functional Requirements
- Development hot-reload via volume mounts
- Environment variables via `.env` file
- Health checks for MySQL container
- `.dockerignore` excludes unnecessary files

## Architecture

```
Docker Compose Network
├── app (Rails + Puma, port 3000)
├── db (MySQL 8, port 3306)
└── redis (optional, port 6379)
```

## Related Code Files

### Files to Create
| File | Purpose |
|------|---------|
| `Dockerfile` | Multi-stage Rails build |
| `docker-compose.yml` | Dev services definition |
| `.dockerignore` | Exclude files from Docker context |
| `.env.example` | Template for env vars |
| `bin/docker-entrypoint` | DB wait + prepare script |
| `config/database.yml` | MySQL connection config |

### Files to Modify
| File | Change |
|------|--------|
| `Gemfile` | Add mysql2, sprockets-rails, dotenv-rails |
| `config/application.rb` | Ensure full Rails mode |

## Implementation Steps

1. **Generate Rails app**
   ```bash
   rails new learning-app --database=mysql --css=none --js=none --skip-test --skip-system-test
   cd learning-app
   ```
   - Do NOT use `--api` flag
   - `--skip-test` because we'll add RSpec later

2. **Switch to Sprockets** (if Rails 8 defaulted to Propshaft)
   - Remove `propshaft` gem from Gemfile
   - Add `sprockets-rails` gem
   - Ensure `config.assets` uses Sprockets

3. **Configure Gemfile**
   Add gems:
   - `mysql2` (~> 0.5)
   - `sprockets-rails`
   - `dotenv-rails` (development, test)
   - `puma` (already default)
   Run `bundle install`

4. **Create `config/database.yml`**
   - Use env vars for host, port, username, password, database name
   - Default host: `db` (Docker service name)
   - Development/test DB names: `learning_app_development`, `learning_app_test`

5. **Create `Dockerfile`**
   - Base: `ruby:3.3-slim` (or latest stable)
   - Install build deps: `build-essential`, `libmysqlclient-dev`, `git`
   - Copy Gemfile, run `bundle install`
   - Copy app code
   - Expose port 3000
   - CMD: `bin/rails server -b 0.0.0.0`

6. **Create `docker-compose.yml`**
   - `app` service: build from Dockerfile, ports `3000:3000`, volumes `.:/app`, depends_on db
   - `db` service: `mysql:8.0`, env vars for root password + DB, ports `3306:3306`, healthcheck
   - `redis` service (optional): `redis:7-alpine`

7. **Create `bin/docker-entrypoint`**
   ```bash
   #!/bin/bash
   set -e
   # Wait for MySQL
   until mysqladmin ping -h"$DB_HOST" --silent; do
     echo "Waiting for MySQL..."
     sleep 2
   done
   # Prepare DB (create + migrate)
   bundle exec rails db:prepare
   exec "$@"
   ```
   Make executable: `chmod +x bin/docker-entrypoint`

8. **Create `.env.example`**
   ```
   DB_HOST=db
   DB_PORT=3306
   DB_USERNAME=root
   DB_PASSWORD=password
   DB_NAME=learning_app_development
   RAILS_ENV=development
   ```

9. **Create `.dockerignore`**
   - Ignore `.git`, `tmp/`, `log/`, `node_modules/`, `.env`

10. **Test the setup**
    ```bash
    docker-compose up --build
    ```
    Verify: `curl http://localhost:3000` returns Rails welcome page.

## Todo List

- [ ] Generate Rails app (full mode, no --api)
- [ ] Configure Sprockets asset pipeline
- [ ] Add mysql2, dotenv-rails gems
- [ ] Create `config/database.yml` with env vars
- [ ] Create `Dockerfile`
- [ ] Create `docker-compose.yml` with MySQL + healthcheck
- [ ] Create `bin/docker-entrypoint` script
- [ ] Create `.env.example`
- [ ] Create `.dockerignore`
- [ ] Run `docker-compose up --build` and verify

## Success Criteria

- `docker-compose up --build` starts without errors
- Rails welcome page accessible at `http://localhost:3000`
- MySQL container passes health check
- `rails db:prepare` runs successfully inside container
- Asset compilation works (`rails assets:precompile` succeeds)

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Propshaft/Sprockets conflict on Rails 8 | High | Medium | Explicitly remove Propshaft, add Sprockets before first boot |
| MySQL connection refused on first boot | Medium | Low | Entrypoint script waits for MySQL; `depends_on` with condition |
| Volume mount permission issues on Linux | Low | Low | Ensure UID/GID match host user |
| Gem native extension build failure | Low | Medium | Install `build-essential` and `libmysqlclient-dev` in Dockerfile |

## Security Considerations

- `.env` file must be in `.gitignore` and `.dockerignore`
- Do not hardcode DB credentials in `database.yml`
- Use strong root password in production `.env`
- Dockerfile should not copy `.env` into image

## Next Steps

- Proceed to [Phase 2: Database & Models](./phase-02-database-models.md)
- Phase 2 depends on this phase for working Rails + Docker + MySQL environment
