---
title: "Phase 2: Database & Models"
description: "Migrations, models, associations, validations, and seed data for all core entities"
status: pending
priority: P1
effort: 5h
dependencies: [phase-01-project-setup]
created: 2026-06-03
---

# Phase 2: Database & Models

## Context Links

- [Brainstorm Report](../brainstorm-dual-mode-rails-education-platform.md)
- [Plan Overview](./plan.md)
- Previous: [Phase 1: Project Setup](./phase-01-project-setup.md)

## Overview

| Field | Value |
|-------|-------|
| **Priority** | P1 |
| **Status** | pending |
| **Effort** | 5h |
| **Description** | Create all database migrations, models with associations/validations, and seed data. This defines the data layer used by both Admin and API modes. |

## Key Insights

- **Single User model with role enum**: DRY approach. `student`, `teacher`, `admin` roles. Teachers can potentially access both admin and API.
- **JSON column for options**: Question options stored as JSON array for flexibility (multiple choice, true/false, fill-in-blank).
- **Test-Question many-to-many**: Use `TestQuestion` join table with `order` column to control question sequence.
- **Submission status machine**: `pending` → `in_progress` → `completed` | `expired`. Prevents concurrent/duplicate submissions.
- **DB-level unique constraint**: `(user_id, test_id)` with `status IN ('in_progress')` prevents a student from starting the same test twice.
- **Points normalization**: `Question.points` default 1; `Test.total_points` is sum of associated question points (computed, not stored redundantly).

## Requirements

### Functional Requirements
- All 7 core models created with proper associations
- Validations prevent invalid data (e.g., empty question content, negative points)
- Seed data creates sample categories, grades, questions, tests, and a default admin user
- Models support both Admin CRUD and API serialization

### Non-Functional Requirements
- Database indexes on foreign keys and frequently queried columns
- JSON column type for `options` (MySQL 8 supports JSON)
- Enum columns use integer-backed enums for performance
- Seeds are idempotent (safe to run multiple times)

## Architecture

```
User
├── has_many :submissions
├── has_many :answers, through: :submissions

Category
├── has_many :questions

Grade
├── has_many :questions
├── has_many :tests

Question
├── belongs_to :category
├── belongs_to :grade
├── belongs_to :user (created_by)
├── has_many :test_questions
├── has_many :tests, through: :test_questions
├── has_many :answers

Test
├── belongs_to :grade
├── belongs_to :user (created_by)
├── has_many :test_questions
├── has_many :questions, through: :test_questions
├── has_many :submissions

TestQuestion (join)
├── belongs_to :test
├── belongs_to :question

Submission
├── belongs_to :user
├── belongs_to :test
├── has_many :answers

Answer
├── belongs_to :submission
├── belongs_to :question
```

## Related Code Files

### Files to Create
| File | Purpose |
|------|---------|
| `db/migrate/xxx_create_users.rb` | Devise fields + role + name |
| `db/migrate/xxx_create_categories.rb` | Danh muc mon hoc |
| `db/migrate/xxx_create_grades.rb` | Khoi lop |
| `db/migrate/xxx_create_questions.rb` | Cau hoi |
| `db/migrate/xxx_create_tests.rb` | Bai kiem tra |
| `db/migrate/xxx_create_test_questions.rb` | Join table |
| `db/migrate/xxx_create_submissions.rb` | Bai lam |
| `db/migrate/xxx_create_answers.rb` | Cau tra loi |
| `app/models/user.rb` | Devise + role enum |
| `app/models/category.rb` | Validations |
| `app/models/grade.rb` | Validations |
| `app/models/question.rb` | Type enum, JSON options |
| `app/models/test.rb` | Computed total_points |
| `app/models/test_question.rb` | Ordering |
| `app/models/submission.rb` | Status machine |
| `app/models/answer.rb` | Correctness check |
| `db/seeds.rb` | Sample data |

### Files to Modify
| File | Change |
|------|--------|
| `Gemfile` | Add `devise` gem |

## Implementation Steps

1. **Add devise gem**
   ```ruby
   gem 'devise'
   ```
   Run `bundle install`.

2. **Generate User migration**
   Fields: `email`, `encrypted_password`, `name`, `role` (integer, default 0), `reset_password_token`, `reset_password_sent_at`, `remember_created_at`, `jti` (string, for JWT denylist).
   Indexes: `email` (unique), `reset_password_token` (unique), `jti`.

3. **Generate Category migration**
   Fields: `name` (string, not null), `description` (text).
   Index: `name` (unique).

4. **Generate Grade migration**
   Fields: `name` (string, not null, e.g., "Lop 1").
   Index: `name` (unique).

5. **Generate Question migration**
   Fields:
   - `content` (text, not null)
   - `question_type` (integer, default 0) — enum: multiple_choice, true_false, fill_in_blank
   - `options` (json)
   - `correct_answer` (string, not null)
   - `explanation` (text)
   - `difficulty` (integer, default 0) — enum: easy, medium, hard
   - `points` (integer, default 1)
   - `active` (boolean, default true)
   - `category_id` (bigint, FK)
   - `grade_id` (bigint, FK)
   - `created_by` (bigint, FK to users)
   Indexes: `category_id`, `grade_id`, `created_by`, `active`.

6. **Generate Test migration**
   Fields:
   - `title` (string, not null)
   - `description` (text)
   - `grade_id` (bigint, FK)
   - `time_limit_minutes` (integer)
   - `passing_score` (integer)
   - `active` (boolean, default true)
   - `created_by` (bigint, FK to users)
   Indexes: `grade_id`, `created_by`, `active`.

7. **Generate TestQuestion migration**
   Fields:
   - `test_id` (bigint, FK)
   - `question_id` (bigint, FK)
   - `order` (integer, default 0)
   Index: `[:test_id, :question_id]` (unique), `[:test_id, :order]`.

8. **Generate Submission migration**
   Fields:
   - `user_id` (bigint, FK)
   - `test_id` (bigint, FK)
   - `score` (integer)
   - `started_at` (datetime)
   - `completed_at` (datetime)
   - `status` (integer, default 0) — enum: pending, in_progress, completed, expired
   Indexes: `user_id`, `test_id`, `[:user_id, :test_id, :status]` (unique, where status = in_progress).

9. **Generate Answer migration**
   Fields:
   - `submission_id` (bigint, FK)
   - `question_id` (bigint, FK)
   - `selected_answer` (string)
   - `is_correct` (boolean)
   - `points_earned` (integer, default 0)
   Indexes: `submission_id`, `question_id`, `[:submission_id, :question_id]` (unique).

10. **Create models with associations and validations**

    **User**
    ```ruby
    devise :database_authenticatable, :registerable,
           :recoverable, :rememberable, :validatable
    enum role: { student: 0, teacher: 1, admin: 2 }
    has_many :submissions, dependent: :destroy
    validates :name, presence: true
    ```

    **Category**
    ```ruby
    has_many :questions, dependent: :nullify
    validates :name, presence: true, uniqueness: true
    ```

    **Grade**
    ```ruby
    has_many :questions, dependent: :nullify
    has_many :tests, dependent: :nullify
    validates :name, presence: true, uniqueness: true
    ```

    **Question**
    ```ruby
    belongs_to :category
    belongs_to :grade
    belongs_to :creator, class_name: 'User', foreign_key: 'created_by'
    has_many :test_questions, dependent: :destroy
    has_many :tests, through: :test_questions
    has_many :answers, dependent: :destroy
    enum question_type: { multiple_choice: 0, true_false: 1, fill_in_blank: 2 }
    enum difficulty: { easy: 0, medium: 1, hard: 2 }
    validates :content, :correct_answer, presence: true
    validates :points, numericality: { greater_than: 0 }
    validate :options_present_for_multiple_choice
    ```

    **Test**
    ```ruby
    belongs_to :grade
    belongs_to :creator, class_name: 'User', foreign_key: 'created_by'
    has_many :test_questions, dependent: :destroy
    has_many :questions, through: :test_questions
    has_many :submissions, dependent: :destroy
    validates :title, presence: true
    validates :time_limit_minutes, numericality: { greater_than: 0 }, allow_nil: true
    ```

    **TestQuestion**
    ```ruby
    belongs_to :test
    belongs_to :question
    validates :order, numericality: { greater_than_or_equal_to: 0 }
    ```

    **Submission**
    ```ruby
    belongs_to :user
    belongs_to :test
    has_many :answers, dependent: :destroy
    enum status: { pending: 0, in_progress: 1, completed: 2, expired: 3 }
    validates :user_id, uniqueness: { scope: :test_id, conditions: -> { in_progress } }
    ```

    **Answer**
    ```ruby
    belongs_to :submission
    belongs_to :question
    validates :selected_answer, presence: true
    ```

11. **Create seed data in `db/seeds.rb`**
    - Create admin user: `admin@example.com / password`
    - Create 5 categories (Toan, Tieng Viet, Khoa Hoc, ...)
    - Create 5 grades (Lop 1 to Lop 5)
    - Create 20 sample questions across categories/grades
    - Create 3 sample tests with associated questions
    - Print summary after seeding

12. **Run migrations and seeds**
    ```bash
    docker-compose exec app bin/rails db:migrate
    docker-compose exec app bin/rails db:seed
    ```

## Todo List

- [ ] Add devise gem to Gemfile
- [ ] Generate User migration (with jti for JWT)
- [ ] Generate Category migration
- [ ] Generate Grade migration
- [ ] Generate Question migration (with JSON options)
- [ ] Generate Test migration
- [ ] Generate TestQuestion join migration
- [ ] Generate Submission migration (with status enum)
- [ ] Generate Answer migration
- [ ] Run `rails db:migrate`
- [ ] Create User model with devise + role enum
- [ ] Create Category model with validations
- [ ] Create Grade model with validations
- [ ] Create Question model with type/difficulty enums
- [ ] Create Test model with associations
- [ ] Create TestQuestion join model
- [ ] Create Submission model with status enum
- [ ] Create Answer model
- [ ] Add DB indexes on all foreign keys
- [ ] Add unique constraints (user+test+in_progress, test+question)
- [ ] Write `db/seeds.rb` with sample data
- [ ] Run seeds and verify in console

## Success Criteria

- All migrations run without errors
- `rails console` can create and query all models
- Associations work bidirectionally (e.g., `test.questions`, `question.tests`)
- Validations reject invalid data (e.g., question without content)
- Unique constraints prevent duplicate in-progress submissions
- Seed data populates all tables with sample records
- `Test.total_points` can be computed as sum of question points

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| JSON column not supported | Low | High | MySQL 8 supports JSON; verify in migration |
| Enum integer values change order | Medium | Medium | Never reorder enum definitions after data exists |
| Circular dependency in associations | Low | Medium | Carefully review `dependent: :destroy` chains |
| Missing index causes slow queries | Medium | Medium | Add indexes on all FKs and query columns |

## Security Considerations

- `correct_answer` stored in plain text — acceptable for this use case, but API must not expose it until after submission
- `created_by` FK ensures audit trail for who created questions/tests
- `active` flag allows soft-disable without deletion
- Passwords hashed by Devise (bcrypt default)

## Next Steps

- Proceed to [Phase 3: ActiveAdmin Setup](./phase-03-activeadmin-setup.md) and [Phase 4: JWT Authentication](./phase-04-jwt-authentication.md)
- Both phases depend on this phase's User model and database structure
