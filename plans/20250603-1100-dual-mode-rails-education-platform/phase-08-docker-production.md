---
title: "Phase 8: Docker Production"
description: "Multi-stage Dockerfile, production docker-compose, environment configuration, and deployment readiness"
status: pending
priority: P2
effort: 3h
dependencies: [phase-07-tests]
created: 2026-06-03
---

# Phase 8: Docker Production

## Context Links

- [Brainstorm Report](../brainstorm-dual-mode-rails-education-platform.md)
- [Plan Overview](./plan.md)
- Previous: [Phase 7: Tests](./phase-07-tests.md)

## Overview

| Field | Value |
|-------|-------|
| **Priority** | P2 |
| **Status** | pending |
| **Effort** | 3h |
| **Description** | Create production-ready Docker configuration with multi-stage builds for smaller image size, production docker-compose with environment-specific settings, health checks, and security hardening. Ensure the app is ready for deployment. |

## Key Insights

- **Multi-stage builds**: Build stage installs gems and compiles assets; runtime stage only has the compiled artifacts. Reduces image size from ~1GB to ~300MB.
- **No dev/test gems in production**: Use `BUNDLE_WITHOUT` to skip development and test gems.
- **Asset precompilation in build**: Precompile assets during Docker build, not at runtime. Requires `SECRET_KEY_BASE` and `RAILS_ENV=production`.
- **Non-root user**: Run the Rails app as a non-root user in production for security.
- **Health checks**: Docker health checks ensure the container is actually serving requests, not just running.
- **Environment variables**: All secrets and config come from environment variables; no secrets in the image.

## Requirements

### Functional Requirements
- `docker-compose -f docker-compose.prod.yml up` runs production stack
- Rails serves requests on port 3000
- MySQL data persisted in Docker volume
- Assets served correctly (or via CDN in future)
- Health check endpoint responds

### Non-Functional Requirements
- Image size under 500MB
- Build time under 5 minutes
- No dev/test gems in production image
- App runs as non-root user (UID 1000)
- Logs go to stdout/stderr (Docker best practice)
- Graceful shutdown on SIGTERM

## Architecture

```
Production Stack
├── app (Rails, port 3000)
│   ├── Build stage: ruby + build deps + bundle install + asset precompile
│   └── Runtime stage: ruby + runtime deps + app code + compiled assets
├── db (MySQL 8, port 3306)
│   └── Persistent volume: mysql_data
└── web (nginx reverse proxy, port 80/443)
    └── Static files, SSL termination, rate limiting
```

## Related Code Files

### Files to Create
| File | Purpose |
|------|---------|
| `Dockerfile.prod` | Multi-stage production Dockerfile |
| `docker-compose.prod.yml` | Production services |
| `config/environments/production.rb` | Production Rails config |
| `config/puma.rb` | Puma production config |
| `bin/docker-entrypoint-prod` | Production entrypoint script |

### Files to Modify
| File | Change |
|------|--------|
| `.env.example` | Add production env vars |
| `.dockerignore` | Ensure no secrets in image |
| `config/database.yml` | Production DB config |

## Implementation Steps

1. **Create `Dockerfile.prod` (multi-stage)**
   ```dockerfile
   # Build stage
   FROM ruby:3.3-slim AS builder

   RUN apt-get update -qq && \
       apt-get install -y --no-install-recommends \
       build-essential libmysqlclient-dev git nodejs npm && \
       rm -rf /var/lib/apt/lists/*

   WORKDIR /app

   COPY Gemfile Gemfile.lock ./
   RUN bundle config set --local deployment 'true' && \
       bundle config set --local without 'development test' && \
       bundle install --jobs 4 --retry 3

   COPY . .

   # Precompile assets (need SECRET_KEY_BASE)
   ENV RAILS_ENV=production
   ENV SECRET_KEY_BASE=dummy
   RUN bundle exec rails assets:precompile

   # Runtime stage
   FROM ruby:3.3-slim AS runtime

   RUN apt-get update -qq && \
       apt-get install -y --no-install-recommends \
       libmysqlclient-dev curl && \
       rm -rf /var/lib/apt/lists/*

   RUN groupadd -r rails && useradd -r -g rails -u 1000 rails

   WORKDIR /app

   COPY --from=builder /usr/local/bundle /usr/local/bundle
   COPY --from=builder /app .

   RUN chown -R rails:rails /app
   USER rails

   EXPOSE 3000

   HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
     CMD curl -f http://localhost:3000/health || exit 1

   ENTRYPOINT ["./bin/docker-entrypoint-prod"]
   CMD ["bundle", "exec", "puma", "-C", "config/puma.rb"]
   ```

2. **Create `bin/docker-entrypoint-prod`**
   ```bash
   #!/bin/bash
   set -e

   echo "Preparing database..."
   bundle exec rails db:prepare

   echo "Starting application..."
   exec "$@"
   ```
   Make executable: `chmod +x bin/docker-entrypoint-prod`

3. **Create `docker-compose.prod.yml`**
   ```yaml
   version: '3.8'

   services:
     app:
       build:
         context: .
         dockerfile: Dockerfile.prod
       ports:
         - "3000:3000"
       environment:
         RAILS_ENV: production
         RAILS_LOG_TO_STDOUT: "1"
         RAILS_SERVE_STATIC_FILES: "1"
         DATABASE_URL: mysql2://${DB_USERNAME}:${DB_PASSWORD}@db:3306/${DB_NAME}
         DEVISE_JWT_SECRET_KEY: ${DEVISE_JWT_SECRET_KEY}
         SECRET_KEY_BASE: ${SECRET_KEY_BASE}
         FRONTEND_URL: ${FRONTEND_URL}
       depends_on:
         db:
           condition: service_healthy
       restart: unless-stopped
       deploy:
         resources:
           limits:
             memory: 512M
           reservations:
             memory: 256M

     db:
       image: mysql:8.0
       volumes:
         - mysql_data:/var/lib/mysql
       environment:
         MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
         MYSQL_DATABASE: ${DB_NAME}
       ports:
         - "3306:3306"
       healthcheck:
         test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
         interval: 10s
         timeout: 5s
         retries: 5
         start_period: 30s
       restart: unless-stopped
       deploy:
         resources:
           limits:
             memory: 1G
           reservations:
             memory: 512M

   volumes:
     mysql_data:
   ```

4. **Update `config/environments/production.rb`**
   ```ruby
   Rails.application.configure do
     config.cache_classes = true
     config.eager_load = true
     config.consider_all_requests_local = false
     config.public_file_server.enabled = ENV['RAILS_SERVE_STATIC_FILES'].present?
     config.assets.compile = false
     config.active_storage.variant_processor = :mini_magick
     config.log_level = :info
     config.log_tags = [:request_id]
     config.logger = ActiveSupport::Logger.new(STDOUT)
     config.active_support.deprecation = :notify
     config.active_record.dump_schema_after_migration = false

     # Force SSL in production (when behind HTTPS proxy)
     config.force_ssl = ENV['FORCE_SSL'].present?
   end
   ```

5. **Update `config/puma.rb`**
   ```ruby
   workers Integer(ENV.fetch('WEB_CONCURRENCY', 2))
   threads_count = Integer(ENV.fetch('RAILS_MAX_THREADS', 5))
   threads threads_count, threads_count

   preload_app!

   rackup DefaultRackup if defined?(DefaultRackup)
   port ENV.fetch('PORT', 3000)
   environment ENV.fetch('RAILS_ENV', 'production')

   on_worker_boot do
     ActiveRecord::Base.establish_connection
   end
   ```

6. **Add health check endpoint**
   `app/controllers/health_controller.rb`:
   ```ruby
   class HealthController < ActionController::API
     def check
       # Check database connectivity
       ActiveRecord::Base.connection.execute('SELECT 1')
       render json: { status: 'ok', timestamp: Time.current.iso8601 }
     rescue StandardError => e
       render json: { status: 'error', message: e.message }, status: :service_unavailable
     end
   end
   ```

   Add to `config/routes.rb`:
   ```ruby
   get '/health', to: 'health#check'
   ```

7. **Update `.env.example` with production vars**
   ```
   # Development
   DB_HOST=db
   DB_PORT=3306
   DB_USERNAME=root
   DB_PASSWORD=password
   DB_NAME=learning_app_development
   RAILS_ENV=development
   DEVISE_JWT_SECRET_KEY=change-me-in-production
   FRONTEND_URL=http://localhost:3001

   # Production
   SECRET_KEY_BASE=generate-with-rails-secret
   FORCE_SSL=true
   WEB_CONCURRENCY=2
   RAILS_MAX_THREADS=5
   ```

8. **Update `.dockerignore`**
   ```
   .git
   .gitignore
   tmp/
   log/
   node_modules/
   .env
   .env.*
   !.env.example
   spec/
   coverage/
   .rspec
   docker-compose*.yml
   Dockerfile*
   README.md
   plans/
   docs/
   ```

9. **Test production build**
   ```bash
   # Generate secret key
   docker-compose exec app bin/rails secret

   # Create production .env file
   cp .env.example .env.prod
   # Edit .env.prod with production values

   # Build and run
   docker-compose -f docker-compose.prod.yml --env-file .env.prod up --build

   # Verify
   curl http://localhost:3000/health
   curl http://localhost:3000/api/v1/tests -H "Authorization: Bearer <token>"
   ```

10. **Production deployment checklist**
    - [ ] Set strong `SECRET_KEY_BASE`
    - [ ] Set strong `DEVISE_JWT_SECRET_KEY`
    - [ ] Configure `FRONTEND_URL` to actual domain
    - [ ] Enable `FORCE_SSL` if behind HTTPS
    - [ ] Set up log aggregation (CloudWatch, Datadog, etc.)
    - [ ] Configure database backups
    - [ ] Set up monitoring and alerting
    - [ ] Run migrations before deploying new version
    - [ ] Pre-warm application (health check passes)

## Todo List

- [ ] Create multi-stage `Dockerfile.prod`
- [ ] Create `bin/docker-entrypoint-prod` script
- [ ] Create `docker-compose.prod.yml`
- [ ] Update `config/environments/production.rb`
- [ ] Update `config/puma.rb` with workers and threads
- [ ] Create health check controller and route
- [ ] Update `.env.example` with production variables
- [ ] Update `.dockerignore`
- [ ] Build production image locally
- [ ] Test production image with `docker-compose -f docker-compose.prod.yml up`
- [ ] Verify health check endpoint
- [ ] Verify API endpoints work in production mode
- [ ] Verify assets are precompiled and served
- [ ] Check image size is under 500MB
- [ ] Document deployment steps

## Success Criteria

- Production Docker image builds successfully
- Image size is under 500MB
- `docker-compose -f docker-compose.prod.yml up` starts all services
- Health check endpoint returns 200 with DB connectivity confirmed
- API endpoints respond correctly in production mode
- Assets are precompiled and served (or 404 if no assets)
- App runs as non-root user (UID 1000)
- No dev/test gems in production image
- Graceful shutdown on SIGTERM
- Database migrations run automatically on startup

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Asset precompilation fails in build | Medium | High | Provide dummy SECRET_KEY_BASE; verify nodejs is available |
| Database connection fails in production | Medium | High | Use `db:prepare` in entrypoint; health check verifies connectivity |
| Image too large | Low | Medium | Multi-stage build; only copy necessary artifacts |
| Secrets leaked in image layers | Low | Critical | Never COPY .env; use runtime env vars only |
| Puma worker memory leaks | Low | Medium | Set memory limits; monitor and restart |

## Security Considerations

- Never commit `.env` or `.env.prod` to git
- Use Docker secrets or external secret manager in production
- Run as non-root user
- No SSH daemon in container
- Minimal attack surface (only necessary packages installed)
- Force SSL in production
- Database not exposed to public internet
- Regular base image updates for security patches

## Next Steps

- Deploy to staging environment for final testing
- Set up CI/CD pipeline for automated builds and deployments
- Configure monitoring (e.g., Prometheus + Grafana)
- Set up log aggregation
- Plan for database backup strategy
- Consider adding nginx reverse proxy for SSL termination and static file serving
