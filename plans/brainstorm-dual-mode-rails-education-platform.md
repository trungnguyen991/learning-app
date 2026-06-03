# Brainstorm Report: Dual-Mode Rails Education Platform

**Date:** 2026-06-03
**Project:** Quản lý câu hỏi & bài test cho học sinh tiểu học
**Stack:** Rails + Docker + MySQL + ActiveAdmin + JWT API + Frontend SPA

---

## 1. Problem Statement & Requirements

### Functional Requirements
- **Admin Mode (ActiveAdmin):** Giáo viên/quản trị viên CRUD câu hỏi, bài test, danh mục, học sinh
- **API Mode:** REST JSON API cho frontend SPA (React/Vue), xác thực JWT
- **Authentication:** 2 hệ thống auth riêng biệt — session-based cho admin, JWT cho API

### Non-Functional Requirements
- Docker + Docker Compose cho development & production
- MySQL làm database chính
- CORS cho frontend SPA
- Asset compilation (ActiveAdmin cần Sprockets)
- Scalable, maintainable codebase

---

## 2. Evaluated Approaches

### Approach A: Full Rails (Recommended)

**Architecture:** Một ứng dụng Rails duy nhất, không dùng `--api` flag.
- API controllers kế thừa `ActionController::API` (skip session/flash/cookies)
- Admin controllers kế thừa `ApplicationController` (full Rails stack)
- ActiveAdmin mount như bình thường

**Pros:**
- ✅ Đơn giản, một codebase, một deployment
- ✅ ActiveAdmin hoạt động ngay không cần workaround
- ✅ Models, validations, business logic được chia sẻ
- ✅ Dễ bảo trì, phù hợp team nhỏ/vừa
- ✅ Rails 7/8 đều hỗ trợ tốt

**Cons:**
- ⚠️ API requests vẫn load một số middleware không cần thiết (impact tối thiểu)
- ⚠️ Khó tách riêng scale API và Admin sau này

---

### Approach B: Rails API-Only + Middleware Restore

**Architecture:** Dùng `rails new --api`, sau đó thêm lại session middleware cho ActiveAdmin.

**Pros:**
- ✅ API có overhead thấp nhất
- ✅ "Pure" API setup

**Cons:**
- ❌ Fragile, dễ break khi upgrade Rails
- ❌ Phức tạp hóa vấn đề không cần thiết
- ❌ ActiveAdmin integration hacky

**Verdict:** ❌ **Từ chối** — KISS nguyên tắc, overhead của Approach A là negligible.

---

### Approach C: Separate Services (Admin App + API App)

**Architecture:** Hai ứng dụng Rails riêng biệt — một cho Admin, một cho API, chia sẻ database.

**Pros:**
- ✅ Scale độc lập — API có thể scale horizontally riêng
- ✅ Deploy độc lập — thay đổi admin không ảnh hưởng API
- ✅ Team lớn có thể làm việc song song dễ hơn

**Cons:**
- ❌ Operational overhead x2 (2 Dockerfile, 2 deploy pipeline)
- ❌ Code duplication — models, validations phải duplicate hoặc dùng gem/engine
- ❌ Database schema changes cần sync 2 apps
- ❌ **YAGNI** — quá mức cần thiết cho dự án education platform

**Verdict:** ⚠️ **Không khuyến nghị cho phase 1** — Nếu traffic tăng đột biến sau này, có thể extract API ra service riêng.

---

## 3. Authentication Strategy Comparison

| Aspect | Option 1: `devise-jwt` | Option 2: Custom JWT (`ruby-jwt`) |
|--------|------------------------|-----------------------------------|
| Integration với Devise | ✅ Native | ⚠️ Manual |
| Maintenance | ⚠️ Có issues Rails 7.1+ (cần verify) | ✅ Active |
| Complexity | Thấp | Trung bình |
| Flexibility | Giới hạn bởi Devise | Cao |
| Revocation | Built-in denylist | Manual implement |

**Recommendation:** `devise-jwt` cho nhanh, **HOẶC** custom JWT service nếu muốn future-proof.

---

## 4. Final Recommended Solution

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Docker Compose Network                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Rails App  │  │   MySQL 8   │  │  Redis (optional)   │  │
│  │  (Puma)     │  │  (3306)     │  │  (6379)             │  │
│  │  Port 3000  │  │             │  │                     │  │
│  └──────┬──────┘  └─────────────┘  └─────────────────────┘  │
└─────────┼─────────────────────────────────────────────────────┘
          │
    ┌─────┴─────┐
    │           │
┌───▼───┐   ┌───▼────┐
│ /admin │   │ /api/v1 │
│(Browser│   │(SPA App)│
│+Devise)│   │+JWT)   │
└────────┘   └─────────┘
```

### Key Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Rails mode | **Full Rails** | ActiveAdmin cần full stack, API dùng `ActionController::API` |
| Asset pipeline | **Sprockets** | ActiveAdmin không hỗ trợ Propshaft (Rails 8 default) |
| Auth Admin | **Devise session-based** | Standard, ActiveAdmin tích hợp native |
| Auth API | **JWT (devise-jwt)** | Phù hợp SPA, stateless |
| API Versioning | **v1 namespace** | `/api/v1/...`, dễ thêm v2 sau này |
| User model | **Single `User` + role enum** | DRY, đơn giản — `student`, `teacher`, `admin` |
| CORS | **rack-cors** | Cần thiết cho SPA cross-origin |
| DB Init | **`db:prepare` + entrypoint script** | Idempotent, Docker-friendly |

### Directory Structure

```
.
├── Dockerfile
├── docker-compose.yml
├── docker-compose.prod.yml
├── .dockerignore
├── .env.example
├── bin/
│   └── docker-entrypoint       # DB wait + prepare
├── app/
│   ├── controllers/
│   │   ├── application_controller.rb
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── base_controller.rb      # ActionController::API + JWT
│   │   │       ├── auth_controller.rb      # login/logout/refresh
│   │   │       ├── questions_controller.rb
│   │   │       ├── tests_controller.rb
│   │   │       └── submissions_controller.rb
│   │   └── admin/
│   │       └── base_controller.rb          # (optional override)
│   ├── models/
│   │   ├── user.rb                         # Devise + JWT
│   │   ├── jwt_denylist.rb                 # Token revocation
│   │   ├── question.rb
│   │   ├── test.rb                         # bài kiểm tra
│   │   ├── test_question.rb                # join table
│   │   ├── submission.rb                   # bài làm của học sinh
│   │   ├── answer.rb                       # câu trả lờii
│   │   ├── category.rb                     # danh mục môn học
│   │   └── grade.rb                        # khối lớp
│   ├── admin/
│   │   ├── dashboard.rb
│   │   ├── user.rb
│   │   ├── question.rb
│   │   ├── test.rb
│   │   └── submission.rb
│   └── serializers/
│       └── api/
│           └── v1/
│               ├── question_serializer.rb
│               ├── test_serializer.rb
│               └── submission_serializer.rb
├── config/
│   ├── routes.rb
│   ├── initializers/
│   │   ├── devise.rb
│   │   ├── cors.rb
│   │   └── active_admin.rb
│   └── database.yml
└── db/
    ├── migrate/
    └── seeds.rb
```

### Core Models

```
User (devise + jwt)
├── id, email, password_digest, role, name, created_at
├── role: enum [student, teacher, admin]
├── has_many :submissions

Category (danh mục môn học)
├── id, name, description, created_at
├── has_many :questions

Grade (khối lớp)
├── id, name (e.g. "Lớp 1", "Lớp 2"), created_at
├── has_many :questions
├── has_many :tests

Question (câu hỏi)
├── id, content, question_type, options(JSON), correct_answer, explanation
├── category_id, grade_id, difficulty, points, active, created_by
├── belongs_to :category
├── belongs_to :grade
├── has_many :test_questions
├── has_many :answers

Test (bài kiểm tra)
├── id, title, description, grade_id, time_limit_minutes, passing_score
├── total_points, active, created_by, created_at
├── belongs_to :grade
├── has_many :test_questions
├── has_many :questions, through: :test_questions
├── has_many :submissions

TestQuestion (join table)
├── test_id, question_id, order, created_at

Submission (bài làm)
├── id, user_id, test_id, score, started_at, completed_at, status
├── belongs_to :user
├── belongs_to :test
├── has_many :answers

Answer (câu trả lờii)
├── id, submission_id, question_id, selected_answer, is_correct, points_earned
├── belongs_to :submission
├── belongs_to :question
```

### API Endpoints (v1)

```
POST   /api/v1/auth/login          → JWT token
POST   /api/v1/auth/refresh        → New access token
DELETE /api/v1/auth/logout         → Revoke token

GET    /api/v1/tests               → List bài test (filter by grade)
GET    /api/v1/tests/:id           → Chi tiết bài test + câu hỏi
POST   /api/v1/tests/:id/start     → Bắt đầu làm bài
POST   /api/v1/submissions/:id/answers → Nộp câu trả lờii
POST   /api/v1/submissions/:id/finish  → Kết thúc bài làm
GET    /api/v1/submissions         → Lịch sử làm bài (student)
GET    /api/v1/submissions/:id     → Chi tiết bài làm + đáp án đúng

GET    /api/v1/profile             → Thông tin user
PATCH  /api/v1/profile             → Cập nhật profile
```

---

## 5. Implementation Considerations & Risks

### Risk 1: devise-jwt Rails 7.1+ Compatibility
- **Impact:** Có thể block upgrade Rails
- **Mitigation:** Pin Rails 7.0.x hoặc chuyển sang custom JWT service nếu gặp lỗi

### Risk 2: ActiveAdmin Asset Pipeline
- **Impact:** Rails 8 default Propshaft không tương thích ActiveAdmin
- **Mitigation:** Luôn dùng Sprockets cho dự án này

### Risk 3: Long-running Test Sessions
- **Impact:** Học sinh làm bài 30-60 phút, JWT access token (15-30 phút) có thể hết hạn giữa chừng
- **Mitigation:** Refresh token tự động ở frontend, hoặc extend expiration cho test session endpoints

### Risk 4: Concurrent Submissions
- **Impact:** Học sinh mở nhiều tab hoặc retry nộp bài
- **Mitigation:** Database-level unique constraint + status machine cho Submission

---

## 6. Success Metrics

- [ ] Admin CRUD hoạt động qua ActiveAdmin
- [ ] API trả về JSON đúng format
- [ ] JWT authentication hoạt động (login/logout/refresh)
- [ ] CORS cho phép frontend SPA gọi API
- [ ] Docker Compose `up` chạy đầy đủ stack
- [ ] Tests pass (unit + integration)

---

## 7. Next Steps

1. **Create implementation plan** with phases
2. **Initialize Rails app** with Docker setup
3. **Configure database** (MySQL) + models
4. **Setup ActiveAdmin** + Devise
5. **Implement API** + JWT auth
6. **Write tests**

---

## 8. Question for User

**Có một điểm cần xác nhận:**

Bạn muốn xác thực Admin như thế nào?

| Option | Description |
|--------|-------------|
| A. **Shared User model** | Một bảng `users` với role enum (`student`, `teacher`, `admin`). Admin đăng nhập qua `/admin/login`. Đơn giản, DRY. |
| B. **Separate AdminUser model** | Bảng `admin_users` riêng cho ActiveAdmin, bảng `users` cho API. Tách biệt hoàn toàn, nhưng duplicate logic. |

**Recommendation:** Option A (shared model) cho dự án education platform — giáo viên có thể vừa quản lý (admin) vừa xem bài làm học sinh qua API nếu cần.
