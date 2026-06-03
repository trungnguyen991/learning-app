---
title: "Dual-Mode Rails Education Platform"
description: "Rails app with ActiveAdmin + JWT API for managing questions & tests for elementary students"
status: pending
priority: P1
effort: 32h
branch: main
tags: [rails, activeadmin, jwt, docker, mysql, education]
created: 2026-06-03
---

# Dual-Mode Rails Education Platform — Implementation Plan

## Context

- **App**: Dual-mode Rails app — Admin (ActiveAdmin) + API (JWT) for managing questions & tests for elementary school students
- **Stack**: Rails 7/8 + Docker + Docker Compose + MySQL + ActiveAdmin + devise-jwt + Sprockets + rack-cors
- **Frontend**: SPA (React/Vue) consuming REST JSON API with JWT auth
- **Admin**: Browser-based with Devise session auth via ActiveAdmin
- **Brainstorm**: [Brainstorm Report](../brainstorm-dual-mode-rails-education-platform.md)

## Architecture Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Rails mode | **Full Rails** | ActiveAdmin needs full stack; API uses `ActionController::API` |
| Asset pipeline | **Sprockets** | ActiveAdmin incompatible with Propshaft (Rails 8 default) |
| Auth Admin | **Devise session-based** | Standard, native ActiveAdmin integration |
| Auth API | **JWT (devise-jwt)** | Stateless, SPA-friendly |
| API Versioning | **v1 namespace** | `/api/v1/...`, easy to add v2 later |
| User model | **Single `User` + role enum** | DRY — `student`, `teacher`, `admin` |
| CORS | **rack-cors** | Required for SPA cross-origin requests |
| DB Init | **`db:prepare` + entrypoint** | Idempotent, Docker-friendly |

## Core Models

```
User (devise + jwt, role enum)
Category (danh mục môn học)
Grade (khối lớp: Lớp 1, Lớp 2,...)
Question (câu hỏi: content, type, options JSON, correct_answer, explanation, difficulty, points)
Test (bài kiểm tra: title, time_limit, passing_score, total_points)
TestQuestion (join: test_id, question_id, order)
Submission (bài làm: user_id, test_id, score, started_at, completed_at, status)
Answer (câu trả lờii: submission_id, question_id, selected_answer, is_correct, points_earned)
```

## Phases

| # | Phase | Status | Effort | Dependencies | File |
|---|-------|--------|--------|--------------|------|
| 1 | [Project Setup](./phase-01-project-setup.md) | pending | 3h | — | `phase-01-project-setup.md` |
| 2 | [Database & Models](./phase-02-database-models.md) | pending | 5h | Phase 1 | `phase-02-database-models.md` |
| 3 | [ActiveAdmin Setup](./phase-03-activeadmin-setup.md) | pending | 4h | Phase 2 | `phase-03-activeadmin-setup.md` |
| 4 | [JWT Authentication](./phase-04-jwt-authentication.md) | pending | 4h | Phase 2 | `phase-04-jwt-authentication.md` |
| 5 | [API Endpoints](./phase-05-api-endpoints.md) | pending | 5h | Phase 4 | `phase-05-api-endpoints.md` |
| 6 | [Admin Features](./phase-06-admin-features.md) | pending | 4h | Phase 3 | `phase-06-admin-features.md` |
| 7 | [Tests](./phase-07-tests.md) | pending | 4h | Phase 5, 6 | `phase-07-tests.md` |
| 8 | [Docker Production](./phase-08-docker-production.md) | pending | 3h | Phase 7 | `phase-08-docker-production.md` |

**Total Effort:** 32h

## API Endpoints (v1)

```
POST   /api/v1/auth/login          → JWT token
POST   /api/v1/auth/refresh        → New access token
DELETE /api/v1/auth/logout         → Revoke token

GET    /api/v1/tests               → List tests (filter by grade)
GET    /api/v1/tests/:id           → Test detail + questions
POST   /api/v1/tests/:id/start     → Start a test

POST   /api/v1/submissions/:id/answers → Submit answer
POST   /api/v1/submissions/:id/finish  → Finish test
GET    /api/v1/submissions         → Submission history
GET    /api/v1/submissions/:id     → Submission detail + correct answers

GET    /api/v1/profile             → User profile
PATCH  /api/v1/profile             → Update profile
```

## Success Criteria

- [ ] Admin CRUD works via ActiveAdmin
- [ ] API returns correct JSON format
- [ ] JWT authentication works (login/logout/refresh)
- [ ] CORS allows frontend SPA to call API
- [ ] Docker Compose `up` runs full stack
- [ ] All tests pass (unit + integration)

## Risk Summary

| Risk | Impact | Mitigation |
|------|--------|------------|
| devise-jwt Rails 7.1+ compatibility | Medium | Pin Rails 7.0.x or switch to custom JWT |
| ActiveAdmin asset pipeline | Medium | Always use Sprockets |
| Long-running test sessions | Medium | Auto-refresh token in frontend |
| Concurrent submissions | Low | DB unique constraint + status machine |
