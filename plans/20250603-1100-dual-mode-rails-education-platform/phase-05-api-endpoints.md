---
title: "Phase 5: API Endpoints"
description: "Implement REST API endpoints for Tests, Questions, Submissions, and Profile"
status: pending
priority: P1
effort: 5h
dependencies: [phase-04-jwt-authentication]
created: 2026-06-03
---

# Phase 5: API Endpoints

## Context Links

- [Brainstorm Report](../brainstorm-dual-mode-rails-education-platform.md)
- [Plan Overview](./plan.md)
- Previous: [Phase 4: JWT Authentication](./phase-04-jwt-authentication.md)

## Overview

| Field | Value |
|-------|-------|
| **Priority** | P1 |
| **Status** | pending |
| **Effort** | 5h |
| **Description** | Implement all REST API endpoints for the education platform: listing tests, starting submissions, submitting answers, finishing tests, viewing history, and profile management. All endpoints require JWT authentication. |

## Key Insights

- **Test detail hides correct answers**: When returning test questions to a student, NEVER include `correct_answer`. Only include it in submission review after the test is completed.
- **Submission lifecycle**: `start` creates a submission in `in_progress` status. `answers` records responses. `finish` computes score and marks `completed`.
- **Auto-expiration**: If `time_limit_minutes` is set, submissions should auto-expire. For MVP, check expiration on `finish` and `show`.
- **Score computation**: Sum of `points_earned` from answers. Each answer's `is_correct` and `points_earned` computed by comparing `selected_answer` with `question.correct_answer`.
- **Idempotent answer submission**: Updating an answer for the same question should overwrite the previous one, not create duplicates.
- **Pagination**: List endpoints should support pagination (default 20 per page).

## Requirements

### Functional Requirements
- `GET /api/v1/tests` — List active tests, filter by `grade_id`
- `GET /api/v1/tests/:id` — Test detail with questions (no correct answers)
- `POST /api/v1/tests/:id/start` — Create in-progress submission
- `POST /api/v1/submissions/:id/answers` — Submit/overwrite answer for a question
- `POST /api/v1/submissions/:id/finish` — Complete submission, compute score
- `GET /api/v1/submissions` — List current user's submissions
- `GET /api/v1/submissions/:id` — Submission detail with correct answers (if completed)
- `GET /api/v1/profile` — Current user profile
- `PATCH /api/v1/profile` — Update profile (name, email)

### Non-Functional Requirements
- JSON responses follow consistent structure: `{ data: ..., meta: { ... } }`
- 404 for missing resources, 422 for validation errors, 403 for unauthorized access
- Pagination via `page` and `per_page` params
- Include total count and page info in `meta`

## Architecture

```
GET    /api/v1/tests               → TestsController#index
GET    /api/v1/tests/:id           → TestsController#show
POST   /api/v1/tests/:id/start     → TestsController#start

POST   /api/v1/submissions/:id/answers → SubmissionsController#answers
POST   /api/v1/submissions/:id/finish  → SubmissionsController#finish
GET    /api/v1/submissions         → SubmissionsController#index
GET    /api/v1/submissions/:id     → SubmissionsController#show

GET    /api/v1/profile             → ProfilesController#show
PATCH  /api/v1/profile             → ProfilesController#update
```

## Related Code Files

### Files to Create
| File | Purpose |
|------|---------|
| `app/controllers/api/v1/tests_controller.rb` | List, show, start test |
| `app/controllers/api/v1/submissions_controller.rb` | Answers, finish, history |
| `app/controllers/api/v1/profiles_controller.rb` | Profile show/update |
| `app/serializers/api/v1/test_serializer.rb` | Test JSON format |
| `app/serializers/api/v1/question_serializer.rb` | Question JSON format |
| `app/serializers/api/v1/submission_serializer.rb` | Submission JSON format |
| `app/serializers/api/v1/answer_serializer.rb` | Answer JSON format |
| `app/serializers/api/v1/user_serializer.rb` | User JSON format |

### Files to Modify
| File | Change |
|------|--------|
| `config/routes.rb` | Add API resource routes |
| `Gemfile` | Add `jsonapi-serializer` or `active_model_serializers` |

## Implementation Steps

1. **Add serializer gem**
   ```ruby
   gem 'jsonapi-serializer'  # Fast, lightweight
   ```
   Run `bundle install`.

2. **Create serializers**

   `app/serializers/api/v1/user_serializer.rb`:
   ```ruby
   module Api
     module V1
       class UserSerializer
         include JSONAPI::Serializer
         attributes :id, :email, :name, :role, :created_at
       end
     end
   end
   ```

   `app/serializers/api/v1/question_serializer.rb`:
   ```ruby
   module Api
     module V1
       class QuestionSerializer
         include JSONAPI::Serializer
         attributes :id, :content, :question_type, :options, :difficulty, :points, :explanation
         # NOTE: correct_answer is intentionally excluded for student-facing endpoints
       end
     end
   end
   ```

   `app/serializers/api/v1/test_serializer.rb`:
   ```ruby
   module Api
     module V1
       class TestSerializer
         include JSONAPI::Serializer
         attributes :id, :title, :description, :time_limit_minutes, :passing_score, :total_points, :active
         belongs_to :grade
         has_many :questions, serializer: QuestionSerializer

         attribute :total_points do |test|
           test.questions.sum(:points)
         end
       end
     end
   end
   ```

   `app/serializers/api/v1/answer_serializer.rb`:
   ```ruby
   module Api
     module V1
       class AnswerSerializer
         include JSONAPI::Serializer
         attributes :id, :selected_answer, :is_correct, :points_earned
         belongs_to :question
       end
     end
   end
   ```

   `app/serializers/api/v1/submission_serializer.rb`:
   ```ruby
   module Api
     module V1
       class SubmissionSerializer
         include JSONAPI::Serializer
         attributes :id, :score, :status, :started_at, :completed_at
         belongs_to :test
         has_many :answers

         attribute :correct_answers do |submission|
           if submission.completed?
             submission.answers.map do |answer|
               {
                 question_id: answer.question_id,
                 correct_answer: answer.question.correct_answer,
                 your_answer: answer.selected_answer,
                 is_correct: answer.is_correct,
                 points_earned: answer.points_earned
               }
             end
           end
         end
       end
     end
   end
   ```

3. **Create `app/controllers/api/v1/tests_controller.rb`**
   ```ruby
   module Api
     module V1
       class TestsController < BaseController
         def index
           tests = Test.active
           tests = tests.where(grade_id: params[:grade_id]) if params[:grade_id].present?
           tests = tests.page(params[:page] || 1).per(params[:per_page] || 20)
           render json: {
             data: TestSerializer.new(tests).serializable_hash[:data],
             meta: pagination_meta(tests)
           }
         end

         def show
           test = Test.active.find(params[:id])
           render json: TestSerializer.new(test).serializable_hash
         end

         def start
           test = Test.active.find(params[:id])

           # Check for existing in-progress submission
           existing = current_user.submissions.in_progress.find_by(test: test)
           if existing
             return render json: { data: SubmissionSerializer.new(existing).serializable_hash[:data] }
           end

           submission = current_user.submissions.create!(
             test: test,
             status: :in_progress,
             started_at: Time.current
           )

           render json: {
             data: SubmissionSerializer.new(submission).serializable_hash[:data],
             message: "Test started successfully"
           }, status: :created
         end

         private

         def pagination_meta(object)
           {
             current_page: object.current_page,
             next_page: object.next_page,
             prev_page: object.prev_page,
             total_pages: object.total_pages,
             total_count: object.total_count
           }
         end
       end
     end
   end
   ```

4. **Create `app/controllers/api/v1/submissions_controller.rb`**
   ```ruby
   module Api
     module V1
       class SubmissionsController < BaseController
         before_action :set_submission, only: [:show, :answers, :finish]
         before_action :ensure_owner, only: [:show, :answers, :finish]
         before_action :ensure_in_progress, only: [:answers, :finish]

         def index
           submissions = current_user.submissions.order(created_at: :desc)
           submissions = submissions.page(params[:page] || 1).per(params[:per_page] || 20)
           render json: {
             data: SubmissionSerializer.new(submissions).serializable_hash[:data],
             meta: pagination_meta(submissions)
           }
         end

         def show
           check_expiration! if @submission.in_progress?
           render json: SubmissionSerializer.new(@submission).serializable_hash
         end

         def answers
           question = @submission.test.questions.find(params[:question_id])
           answer = @submission.answers.find_or_initialize_by(question: question)

           answer.selected_answer = params[:selected_answer]
           answer.is_correct = (answer.selected_answer == question.correct_answer)
           answer.points_earned = answer.is_correct ? question.points : 0
           answer.save!

           render json: AnswerSerializer.new(answer).serializable_hash
         end

         def finish
           check_expiration!

           @submission.update!(
             status: :completed,
             completed_at: Time.current,
             score: @submission.answers.sum(:points_earned)
           )

           render json: {
             data: SubmissionSerializer.new(@submission).serializable_hash[:data],
             message: "Test completed successfully"
           }
         end

         private

         def set_submission
           @submission = Submission.find(params[:id])
         end

         def ensure_owner
           unless @submission.user_id == current_user.id
             render json: { error: "Forbidden" }, status: :forbidden
           end
         end

         def ensure_in_progress
           unless @submission.in_progress?
             render json: { error: "Submission is not in progress" }, status: :unprocessable_entity
           end
         end

         def check_expiration!
           return unless @submission.test.time_limit_minutes.present?

           expires_at = @submission.started_at + @submission.test.time_limit_minutes.minutes
           if Time.current > expires_at
             @submission.update!(status: :expired, completed_at: Time.current)
             render json: { error: "Test time has expired" }, status: :unprocessable_entity
           end
         end

         def pagination_meta(object)
           {
             current_page: object.current_page,
             next_page: object.next_page,
             prev_page: object.prev_page,
             total_pages: object.total_pages,
             total_count: object.total_count
           }
         end
       end
     end
   end
   ```

5. **Create `app/controllers/api/v1/profiles_controller.rb`**
   ```ruby
   module Api
     module V1
       class ProfilesController < BaseController
         def show
           render json: UserSerializer.new(current_user).serializable_hash
         end

         def update
           if current_user.update(profile_params)
             render json: UserSerializer.new(current_user).serializable_hash
           else
             render json: { errors: current_user.errors.full_messages }, status: :unprocessable_entity
           end
         end

         private

         def profile_params
           params.permit(:name, :email)
         end
       end
     end
   end
   ```

6. **Add Kaminari for pagination**
   ```ruby
   gem 'kaminari'
   ```
   Run `bundle install`.

7. **Update `config/routes.rb`**
   ```ruby
   Rails.application.routes.draw do
     devise_for :users
     ActiveAdmin.routes(self)

     namespace :api do
       namespace :v1 do
         # Auth
         post 'auth/login', to: 'auth#login'
         post 'auth/refresh', to: 'auth#refresh'
         delete 'auth/logout', to: 'auth#logout'

         # Tests
         resources :tests, only: [:index, :show] do
           member do
             post :start
           end
         end

         # Submissions
         resources :submissions, only: [:index, :show] do
           member do
             post :answers
             post :finish
           end
         end

         # Profile
         get 'profile', to: 'profiles#show'
         patch 'profile', to: 'profiles#update'
       end
     end
   end
   ```

8. **Test all endpoints**
   ```bash
   # List tests
   curl http://localhost:3000/api/v1/tests -H "Authorization: Bearer <token>"

   # Show test
   curl http://localhost:3000/api/v1/tests/1 -H "Authorization: Bearer <token>"

   # Start test
   curl -X POST http://localhost:3000/api/v1/tests/1/start -H "Authorization: Bearer <token>"

   # Submit answer
   curl -X POST http://localhost:3000/api/v1/submissions/1/answers \
     -H "Authorization: Bearer <token>" \
     -H "Content-Type: application/json" \
     -d '{"question_id":1,"selected_answer":"A"}'

   # Finish test
   curl -X POST http://localhost:3000/api/v1/submissions/1/finish \
     -H "Authorization: Bearer <token>"

   # View profile
   curl http://localhost:3000/api/v1/profile -H "Authorization: Bearer <token>"
   ```

## Todo List

- [ ] Add `jsonapi-serializer` and `kaminari` gems
- [ ] Create `UserSerializer`
- [ ] Create `QuestionSerializer` (without correct_answer)
- [ ] Create `TestSerializer` with computed total_points
- [ ] Create `AnswerSerializer`
- [ ] Create `SubmissionSerializer` with conditional correct_answers
- [ ] Create `app/controllers/api/v1/tests_controller.rb`
- [ ] Create `app/controllers/api/v1/submissions_controller.rb`
- [ ] Create `app/controllers/api/v1/profiles_controller.rb`
- [ ] Update `config/routes.rb` with all API routes
- [ ] Test `GET /api/v1/tests` with pagination
- [ ] Test `GET /api/v1/tests/:id` hides correct answers
- [ ] Test `POST /api/v1/tests/:id/start` creates submission
- [ ] Test `POST /api/v1/submissions/:id/answers` records and scores answer
- [ ] Test `POST /api/v1/submissions/:id/finish` computes total score
- [ ] Test `GET /api/v1/submissions/:id` shows correct answers after completion
- [ ] Test time limit expiration
- [ ] Test `GET/PATCH /api/v1/profile`

## Success Criteria

- All API endpoints return correct JSON structure
- Test list supports filtering by grade and pagination
- Test detail does NOT expose `correct_answer` to students
- Starting a test creates an `in_progress` submission
- Submitting answers computes correctness and points
- Finishing a test calculates total score and marks completed
- Submission detail shows correct answers only after completion
- Expired submissions return appropriate error
- Profile endpoints work for authenticated user
- 403 returned when accessing another user's submission
- Pagination metadata included in list responses

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Correct answer leaked to students | Medium | Critical | Serializer explicitly excludes it; add request spec |
| Race condition on concurrent submissions | Low | Medium | DB unique constraint on user+test+in_progress |
| Score calculation incorrect | Medium | High | Unit test scoring logic thoroughly |
| Time limit not enforced | Low | Medium | Check expiration on every relevant action |
| N+1 queries on list endpoints | Medium | Medium | Use `includes` in controllers |

## Security Considerations

- `correct_answer` must never be in responses to uncompleted submissions
- Students can only access their own submissions (ownership check)
- `finish` action is idempotent — calling twice should not change score
- Answers for non-test questions are rejected (validate question belongs to test)
- Rate limit `answers` endpoint to prevent brute-force guessing
- Input sanitization on `selected_answer` (prevent injection)

## Next Steps

- Proceed to [Phase 6: Admin Features](./phase-06-admin-features.md) for deeper ActiveAdmin customizations
- Then [Phase 7: Tests](./phase-07-tests.md) to verify all endpoints
