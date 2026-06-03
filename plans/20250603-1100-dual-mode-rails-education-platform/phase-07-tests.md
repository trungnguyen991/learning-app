---
title: "Phase 7: Tests"
description: "Write unit tests, request specs, and integration tests for models, API endpoints, and admin features"
status: pending
priority: P1
effort: 4h
dependencies: [phase-05-api-endpoints, phase-06-admin-features]
created: 2026-06-03
---

# Phase 7: Tests

## Context Links

- [Brainstorm Report](../brainstorm-dual-mode-rails-education-platform.md)
- [Plan Overview](./plan.md)
- Previous: [Phase 5: API Endpoints](./phase-05-api-endpoints.md), [Phase 6: Admin Features](./phase-06-admin-features.md)

## Overview

| Field | Value |
|-------|-------|
| **Priority** | P1 |
| **Status** | pending |
| **Effort** | 4h |
| **Description** | Set up RSpec testing framework with FactoryBot and Faker. Write comprehensive tests for models (validations, associations, business logic), API request specs (all endpoints, auth, error cases), and integration tests for critical user flows. |

## Key Insights

- **Test the real code**: Do not use mocks for database operations. Use real records created via factories.
- **Request specs over controller specs**: RSpec team recommends request specs for API testing as they test the full stack (routing, middleware, controller).
- **JWT auth in tests**: Create a helper method that generates a valid JWT token for a test user and sets the Authorization header.
- **Separate test database**: Tests run against `learning_app_test` database. Use `database_cleaner` or RSpec's built-in transactional fixtures.
- **Coverage target**: 80%+ for models, 100% for API endpoints (all status codes).

## Requirements

### Functional Requirements
- Model specs for all 7 core models
- Request specs for all API endpoints (happy path + error cases)
- Authentication specs (login, logout, refresh, unauthorized access)
- Authorization specs (student cannot access admin, user cannot see others' submissions)
- Integration spec for complete test-taking flow

### Non-Functional Requirements
- Tests run in under 2 minutes total
- Factory definitions are DRY and realistic
- Test database is cleaned between examples
- Parallel test execution supported

## Architecture

```
spec/
├── factories/
│   ├── users.rb
│   ├── categories.rb
│   ├── grades.rb
│   ├── questions.rb
│   ├── tests.rb
│   ├── test_questions.rb
│   ├── submissions.rb
│   └── answers.rb
├── models/
│   ├── user_spec.rb
│   ├── question_spec.rb
│   ├── test_spec.rb
│   ├── submission_spec.rb
│   └── answer_spec.rb
├── requests/
│   ├── api/
│   │   └── v1/
│   │       ├── auth_spec.rb
│   │       ├── tests_spec.rb
│   │       ├── submissions_spec.rb
│   │       └── profiles_spec.rb
│   └── admin/
│       └── dashboard_spec.rb
├── support/
│   ├── factory_bot.rb
│   └── auth_helpers.rb
└── rails_helper.rb
```

## Related Code Files

### Files to Create
| File | Purpose |
|------|---------|
| `.rspec` | RSpec configuration |
| `spec/rails_helper.rb` | Test environment setup |
| `spec/spec_helper.rb` | RSpec global config |
| `spec/support/factory_bot.rb` | FactoryBot integration |
| `spec/support/auth_helpers.rb` | JWT auth helper methods |
| `spec/factories/*.rb` | Factory definitions |
| `spec/models/*.rb` | Model unit tests |
| `spec/requests/api/v1/*.rb` | API request tests |

### Files to Modify
| File | Change |
|------|--------|
| `Gemfile` | Add rspec-rails, factory_bot_rails, faker |

## Implementation Steps

1. **Add test gems**
   ```ruby
   group :development, :test do
     gem 'rspec-rails'
     gem 'factory_bot_rails'
     gem 'faker'
   end
   ```
   Run `bundle install` and `rails generate rspec:install`.

2. **Configure `spec/rails_helper.rb`**
   ```ruby
   require 'spec_helper'
   ENV['RAILS_ENV'] ||= 'test'
   require_relative '../config/environment'
   abort("Running in production mode!") if Rails.env.production?
   require 'rspec/rails'
   require 'factory_bot_rails'

   Dir[Rails.root.join('spec', 'support', '**', '*.rb')].sort.each { |f| require f }

   RSpec.configure do |config|
     config.fixture_paths = ["#{::Rails.root}/spec/fixtures"]
     config.use_transactional_fixtures = true
     config.infer_spec_type_from_file_location!
     config.filter_rails_from_backtrace!
   end
   ```

3. **Create `spec/support/factory_bot.rb`**
   ```ruby
   RSpec.configure do |config|
     config.include FactoryBot::Syntax::Methods
   end
   ```

4. **Create `spec/support/auth_helpers.rb`**
   ```ruby
   module AuthHelpers
     def auth_headers(user)
       token = Warden::JWTAuth::UserEncoder.new.call(user, :user, nil).first
       { 'Authorization' => "Bearer #{token}", 'Content-Type' => 'application/json' }
     end
   end

   RSpec.configure do |config|
     config.include AuthHelpers, type: :request
   end
   ```

5. **Create factories**

   `spec/factories/users.rb`:
   ```ruby
   FactoryBot.define do
     factory :user do
       email { Faker::Internet.email }
       name { Faker::Name.name }
       password { 'password123' }
       role { :student }

       trait :admin do
         role { :admin }
       end

       trait :teacher do
         role { :teacher }
       end
     end
   end
   ```

   `spec/factories/categories.rb`:
   ```ruby
   FactoryBot.define do
     factory :category do
       name { Faker::Educator.subject }
       description { Faker::Lorem.sentence }
     end
   end
   ```

   `spec/factories/grades.rb`:
   ```ruby
   FactoryBot.define do
     factory :grade do
       sequence(:name) { |n| "Lop #{n}" }
     end
   end
   ```

   `spec/factories/questions.rb`:
   ```ruby
   FactoryBot.define do
     factory :question do
       content { Faker::Lorem.question }
       question_type { :multiple_choice }
       options { ['A', 'B', 'C', 'D'].to_json }
       correct_answer { 'A' }
       explanation { Faker::Lorem.sentence }
       difficulty { :medium }
       points { 1 }
       active { true }
       association :category
       association :grade
       association :creator, factory: :user, role: :teacher
     end
   end
   ```

   `spec/factories/tests.rb`:
   ```ruby
   FactoryBot.define do
     factory :test do
       title { Faker::Educator.course_name }
       description { Faker::Lorem.paragraph }
       time_limit_minutes { 30 }
       passing_score { 50 }
       active { true }
       association :grade
       association :creator, factory: :user, role: :teacher

       trait :with_questions do
         after(:create) do |test|
           create_list(:question, 5, grade: test.grade).each_with_index do |q, i|
             create(:test_question, test: test, question: q, order: i)
           end
         end
       end
     end
   end
   ```

   `spec/factories/test_questions.rb`:
   ```ruby
   FactoryBot.define do
     factory :test_question do
       association :test
       association :question
       sequence(:order) { |n| n }
     end
   end
   ```

   `spec/factories/submissions.rb`:
   ```ruby
   FactoryBot.define do
     factory :submission do
       association :user
       association :test
       status { :in_progress }
       started_at { Time.current }

       trait :completed do
         status { :completed }
         completed_at { Time.current }
         score { 5 }
       end
     end
   end
   ```

   `spec/factories/answers.rb`:
   ```ruby
   FactoryBot.define do
     factory :answer do
       association :submission
       association :question
       selected_answer { 'A' }
       is_correct { true }
       points_earned { 1 }
     end
   end
   ```

6. **Write model specs**

   `spec/models/user_spec.rb`:
   ```ruby
   RSpec.describe User, type: :model do
     describe 'validations' do
       it { should validate_presence_of(:name) }
       it { should validate_presence_of(:email) }
       it { should validate_uniqueness_of(:email).case_insensitive }
     end

     describe 'associations' do
       it { should have_many(:submissions).dependent(:destroy) }
     end

     describe 'enums' do
       it { should define_enum_for(:role).with_values(student: 0, teacher: 1, admin: 2) }
     end

     describe '#admin?' do
       it 'returns true for admin role' do
         expect(build(:user, :admin).admin?).to be true
       end

       it 'returns false for student role' do
         expect(build(:user).admin?).to be false
       end
     end
   end
   ```

   `spec/models/question_spec.rb`:
   ```ruby
   RSpec.describe Question, type: :model do
     describe 'validations' do
       it { should validate_presence_of(:content) }
       it { should validate_presence_of(:correct_answer) }
       it { should validate_numericality_of(:points).is_greater_than(0) }
     end

     describe 'associations' do
       it { should belong_to(:category) }
       it { should belong_to(:grade) }
       it { should have_many(:test_questions).dependent(:destroy) }
       it { should have_many(:answers).dependent(:destroy) }
     end

     describe 'custom validation' do
       it 'requires options for multiple choice' do
         question = build(:question, question_type: :multiple_choice, options: nil)
         expect(question).not_to be_valid
       end
     end
   end
   ```

   `spec/models/submission_spec.rb`:
   ```ruby
   RSpec.describe Submission, type: :model do
     describe 'validations' do
       it 'prevents duplicate in-progress submissions' do
         user = create(:user)
         test = create(:test)
         create(:submission, user: user, test: test, status: :in_progress)
         duplicate = build(:submission, user: user, test: test, status: :in_progress)
         expect(duplicate).not_to be_valid
       end
     end

     describe 'associations' do
       it { should belong_to(:user) }
       it { should belong_to(:test) }
       it { should have_many(:answers).dependent(:destroy) }
     end
   end
   ```

7. **Write request specs**

   `spec/requests/api/v1/auth_spec.rb`:
   ```ruby
   RSpec.describe 'API V1 Authentication', type: :request do
     describe 'POST /api/v1/auth/login' do
       let!(:user) { create(:user, email: 'test@example.com', password: 'password123') }

       it 'returns JWT token for valid credentials' do
         post '/api/v1/auth/login', params: { email: 'test@example.com', password: 'password123' }
         expect(response).to have_http_status(:ok)
         expect(JSON.parse(response.body)).to have_key('token')
       end

       it 'returns 401 for invalid credentials' do
         post '/api/v1/auth/login', params: { email: 'test@example.com', password: 'wrong' }
         expect(response).to have_http_status(:unauthorized)
       end
     end

     describe 'DELETE /api/v1/auth/logout' do
       let!(:user) { create(:user) }

       it 'revokes the token' do
         delete '/api/v1/auth/logout', headers: auth_headers(user)
         expect(response).to have_http_status(:no_content)
       end

       it 'returns 401 without token' do
         delete '/api/v1/auth/logout'
         expect(response).to have_http_status(:unauthorized)
       end
     end
   end
   ```

   `spec/requests/api/v1/tests_spec.rb`:
   ```ruby
   RSpec.describe 'API V1 Tests', type: :request do
     let!(:user) { create(:user) }
     let!(:test_record) { create(:test, :with_questions) }

     describe 'GET /api/v1/tests' do
       it 'returns list of tests' do
         get '/api/v1/tests', headers: auth_headers(user)
         expect(response).to have_http_status(:ok)
         expect(JSON.parse(response.body)['data']).to be_an(Array)
       end

       it 'filters by grade' do
         get '/api/v1/tests', params: { grade_id: test_record.grade_id }, headers: auth_headers(user)
         data = JSON.parse(response.body)['data']
         expect(data.all? { |t| t['relationships']['grade']['data']['id'].to_i == test_record.grade_id }).to be true
       end

       it 'returns 401 without auth' do
         get '/api/v1/tests'
         expect(response).to have_http_status(:unauthorized)
       end
     end

     describe 'GET /api/v1/tests/:id' do
       it 'returns test without correct answers' do
         get "/api/v1/tests/#{test_record.id}", headers: auth_headers(user)
         expect(response).to have_http_status(:ok)
         body = JSON.parse(response.body)
         questions = body.dig('data', 'relationships', 'questions', 'data')
         # Verify correct_answer is not exposed
       end
     end

     describe 'POST /api/v1/tests/:id/start' do
       it 'creates an in-progress submission' do
         post "/api/v1/tests/#{test_record.id}/start", headers: auth_headers(user)
         expect(response).to have_http_status(:created)
         expect(JSON.parse(response.body)['data']['attributes']['status']).to eq('in_progress')
       end

       it 'returns existing submission if already in progress' do
         create(:submission, user: user, test: test_record, status: :in_progress)
         post "/api/v1/tests/#{test_record.id}/start", headers: auth_headers(user)
         expect(response).to have_http_status(:ok)
       end
     end
   end
   ```

   `spec/requests/api/v1/submissions_spec.rb`:
   ```ruby
   RSpec.describe 'API V1 Submissions', type: :request do
     let!(:user) { create(:user) }
     let!(:test_record) { create(:test, :with_questions) }
     let!(:submission) { create(:submission, user: user, test: test_record, status: :in_progress) }
     let!(:question) { test_record.questions.first }

     describe 'POST /api/v1/submissions/:id/answers' do
       it 'records a correct answer' do
         post "/api/v1/submissions/#{submission.id}/answers",
              params: { question_id: question.id, selected_answer: question.correct_answer },
              headers: auth_headers(user)
         expect(response).to have_http_status(:ok)
         expect(JSON.parse(response.body)['data']['attributes']['is_correct']).to be true
       end

       it 'records an incorrect answer' do
         post "/api/v1/submissions/#{submission.id}/answers",
              params: { question_id: question.id, selected_answer: 'WRONG' },
              headers: auth_headers(user)
         expect(response).to have_http_status(:ok)
         expect(JSON.parse(response.body)['data']['attributes']['is_correct']).to be false
       end

       it 'returns 403 for other user submission' do
         other_user = create(:user)
         post "/api/v1/submissions/#{submission.id}/answers",
              params: { question_id: question.id, selected_answer: 'A' },
              headers: auth_headers(other_user)
         expect(response).to have_http_status(:forbidden)
       end
     end

     describe 'POST /api/v1/submissions/:id/finish' do
       before do
         create(:answer, submission: submission, question: question, is_correct: true, points_earned: 1)
       end

       it 'completes the submission and calculates score' do
         post "/api/v1/submissions/#{submission.id}/finish", headers: auth_headers(user)
         expect(response).to have_http_status(:ok)
         expect(JSON.parse(response.body)['data']['attributes']['status']).to eq('completed')
       end
     end
   end
   ```

8. **Add integration spec for complete flow**
   `spec/requests/api/v1/test_taking_flow_spec.rb`:
   ```ruby
   RSpec.describe 'Complete Test Taking Flow', type: :request do
     let!(:student) { create(:user, role: :student) }
     let!(:test_record) { create(:test, :with_questions, time_limit_minutes: 30) }

     it 'allows a student to take a test from start to finish' do
       # 1. Login
       post '/api/v1/auth/login', params: { email: student.email, password: 'password123' }
       token = JSON.parse(response.body)['token']
       headers = { 'Authorization' => "Bearer #{token}", 'Content-Type' => 'application/json' }

       # 2. List tests
       get '/api/v1/tests', headers: headers
       expect(response).to have_http_status(:ok)
       test_id = JSON.parse(response.body)['data'].first['id']

       # 3. View test detail
       get "/api/v1/tests/#{test_id}", headers: headers
       expect(response).to have_http_status(:ok)
       questions = JSON.parse(response.body).dig('data', 'relationships', 'questions', 'data')

       # 4. Start test
       post "/api/v1/tests/#{test_id}/start", headers: headers
       expect(response).to have_http_status(:created)
       submission_id = JSON.parse(response.body)['data']['id']

       # 5. Submit answers
       questions.each do |q|
         post "/api/v1/submissions/#{submission_id}/answers",
              params: { question_id: q['id'], selected_answer: 'A' },
              headers: headers
         expect(response).to have_http_status(:ok)
       end

       # 6. Finish test
       post "/api/v1/submissions/#{submission_id}/finish", headers: headers
       expect(response).to have_http_status(:ok)
       result = JSON.parse(response.body)
       expect(result['data']['attributes']['status']).to eq('completed')
       expect(result['data']['attributes']).to have_key('score')

       # 7. View submission history
       get '/api/v1/submissions', headers: headers
       expect(response).to have_http_status(:ok)
       expect(JSON.parse(response.body)['data']).not_to be_empty
     end
   end
   ```

9. **Run tests**
   ```bash
   docker-compose exec app bundle exec rspec
   ```

## Todo List

- [ ] Add rspec-rails, factory_bot_rails, faker gems
- [ ] Run `rails generate rspec:install`
- [ ] Configure `spec/rails_helper.rb`
- [ ] Create `spec/support/factory_bot.rb`
- [ ] Create `spec/support/auth_helpers.rb`
- [ ] Create all factory definitions
- [ ] Write User model spec
- [ ] Write Question model spec
- [ ] Write Test model spec
- [ ] Write Submission model spec
- [ ] Write Answer model spec
- [ ] Write Auth request spec (login, logout, unauthorized)
- [ ] Write Tests request spec (index, show, start)
- [ ] Write Submissions request spec (answers, finish, ownership)
- [ ] Write Profiles request spec
- [ ] Write integration spec for complete test flow
- [ ] Run full test suite and fix failures

## Success Criteria

- All model specs pass
- All request specs pass
- Integration spec passes end-to-end
- Test suite runs in under 2 minutes
- No test uses mocks for database operations
- Coverage report shows 80%+ for models, 100% for API endpoints
- All error cases tested (401, 403, 404, 422)

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| JWT token generation fails in tests | Medium | High | Use Warden encoder directly; verify secret key |
| Factory associations create circular dependencies | Low | Medium | Review factory definitions carefully |
| Database not cleaned between tests | Low | High | Use transactional fixtures; verify config |
| Tests become slow | Medium | Medium | Avoid creating unnecessary records; use `build_stubbed` where appropriate |

## Security Considerations

- Test database must never connect to production database
- Do not use real passwords in factories (use consistent test password)
- Test that correct_answer is NOT exposed in API responses
- Test that users cannot access other users' submissions
- Test that expired tokens are rejected

## Next Steps

- Proceed to [Phase 8: Docker Production](./phase-08-docker-production.md)
- Fix any failing tests before moving to production deployment
