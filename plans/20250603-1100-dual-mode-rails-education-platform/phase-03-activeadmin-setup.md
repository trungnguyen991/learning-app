---
title: "Phase 3: ActiveAdmin Setup"
description: "Install and configure Devise, ActiveAdmin, and the admin dashboard for browser-based management"
status: pending
priority: P1
effort: 4h
dependencies: [phase-02-database-models]
created: 2026-06-03
---

# Phase 3: ActiveAdmin Setup

## Context Links

- [Brainstorm Report](../brainstorm-dual-mode-rails-education-platform.md)
- [Plan Overview](./plan.md)
- Previous: [Phase 2: Database & Models](./phase-02-database-models.md)

## Overview

| Field | Value |
|-------|-------|
| **Priority** | P1 |
| **Status** | pending |
| **Effort** | 4h |
| **Description** | Install ActiveAdmin with Devise session-based authentication. Configure admin dashboard, register all core resources, and set up authorization so only `admin` and `teacher` roles can access the admin panel. |

## Key Insights

- **Shared User model**: ActiveAdmin uses the same `User` model as the API. The `role` enum determines admin access. No separate `AdminUser` model needed (DRY).
- **Devise session auth**: ActiveAdmin integrates natively with Devise's session-based authentication. This is separate from the JWT auth used by the API.
- **Authorization**: Use `ActiveAdmin::AuthorizationAdapter` or simple `before_action` checks to restrict access to `admin` and `teacher` roles.
- **Sprockets required**: ActiveAdmin's CSS/JS assets are compiled via Sprockets. Ensure `app/assets` directory exists and `config.assets` is properly configured.
- **Dashboard customization**: Override `app/admin/dashboard.rb` to show education-specific stats (total questions, tests, submissions, recent activity).

## Requirements

### Functional Requirements
- `/admin` route serves ActiveAdmin interface
- Login page at `/admin/login` (Devise)
- Only users with `admin` or `teacher` role can access admin panel
- CRUD pages for: Users, Categories, Grades, Questions, Tests, Submissions
- Dashboard shows key metrics

### Non-Functional Requirements
- Admin assets compile without errors
- Responsive layout for basic tablet use
- Search and filter on all index pages
- Batch actions for common operations

## Architecture

```
Browser → /admin/login → Devise (session) → ActiveAdmin
                              ↑
                        User.role in [admin, teacher]
```

## Related Code Files

### Files to Create
| File | Purpose |
|------|---------|
| `app/admin/dashboard.rb` | Custom dashboard with education stats |
| `app/admin/users.rb` | User management |
| `app/admin/categories.rb` | Category CRUD |
| `app/admin/grades.rb` | Grade CRUD |
| `app/admin/questions.rb` | Question CRUD with filters |
| `app/admin/tests.rb` | Test CRUD with question association |
| `app/admin/submissions.rb` | View submissions with filtering |
| `app/admin/answers.rb` | View answers (read-only) |
| `app/controllers/admin/base_controller.rb` | Optional: role check override |

### Files to Modify
| File | Change |
|------|--------|
| `Gemfile` | Add `activeadmin`, `sassc-rails` |
| `config/routes.rb` | `ActiveAdmin.routes(self)` |
| `config/initializers/active_admin.rb` | Authentication, authorization, site title |
| `app/models/user.rb` | Ensure Devise modules include `:database_authenticatable` |

## Implementation Steps

1. **Add ActiveAdmin gems**
   ```ruby
   gem 'activeadmin'
   gem 'sassc-rails'  # Required for ActiveAdmin CSS compilation
   ```
   Run `bundle install`.

2. **Run ActiveAdmin generator**
   ```bash
   rails generate active_admin:install --user_class=User
   ```
   This creates:
   - `config/initializers/active_admin.rb`
   - `app/admin/dashboard.rb`
   - `app/assets/javascripts/active_admin.js`
   - `app/assets/stylesheets/active_admin.scss`
   - Devise routes (if not already present)

3. **Configure `config/initializers/active_admin.rb`**
   ```ruby
   config.site_title = "Education Platform Admin"
   config.authentication_method = :authenticate_active_admin_user!
   config.current_user_method = :current_user
   config.logout_link_path = :destroy_user_session_path
   config.logout_link_method = :delete
   config.batch_actions = true
   config.filter_attributes = [:encrypted_password, :password, :password_confirmation]
   ```

4. **Add admin authentication method to `ApplicationController`**
   ```ruby
   def authenticate_active_admin_user!
     authenticate_user!
     unless current_user.admin? || current_user.teacher?
       flash[:alert] = "You are not authorized to access this resource!"
       redirect_to(root_path)
     end
   end
   ```

5. **Update `config/routes.rb`**
   ```ruby
   devise_for :users
   ActiveAdmin.routes(self)
   # ... API routes will be added in Phase 4/5
   ```

6. **Create `app/admin/dashboard.rb`**
   ```ruby
   ActiveAdmin.register_page "Dashboard" do
     menu priority: 1, label: proc { I18n.t("active_admin.dashboard") }

     content title: proc { I18n.t("active_admin.dashboard") } do
       columns do
         column do
           panel "Statistics" do
             ul do
               li "Total Users: #{User.count}"
               li "Total Questions: #{Question.count}"
               li "Total Tests: #{Test.count}"
               li "Total Submissions: #{Submission.count}"
               li "Pending Submissions: #{Submission.in_progress.count}"
             end
           end
         end

         column do
           panel "Recent Submissions" do
             table_for Submission.order(created_at: :desc).limit(10) do
               column("Student") { |s| s.user.name }
               column("Test") { |s| s.test.title }
               column("Score") { |s| s.score }
               column("Status") { |s| s.status }
               column("Date") { |s| s.created_at }
             end
           end
         end
       end
     end
   end
   ```

7. **Register `app/admin/users.rb`**
   ```ruby
   ActiveAdmin.register User do
     permit_params :email, :name, :role, :password, :password_confirmation

     index do
       selectable_column
       id_column
       column :email
       column :name
       column :role
       column :created_at
       actions
     end

     filter :email
     filter :name
     filter :role, as: :select, collection: User.roles

     form do |f|
       f.inputs do
         f.input :email
         f.input :name
         f.input :role, as: :select, collection: User.roles.keys
         f.input :password
         f.input :password_confirmation
       end
       f.actions
     end
   end
   ```

8. **Register `app/admin/categories.rb`**
   ```ruby
   ActiveAdmin.register Category do
     permit_params :name, :description
     filter :name
   end
   ```

9. **Register `app/admin/grades.rb`**
   ```ruby
   ActiveAdmin.register Grade do
     permit_params :name
     filter :name
   end
   ```

10. **Register `app/admin/questions.rb`**
    ```ruby
    ActiveAdmin.register Question do
      permit_params :content, :question_type, :options, :correct_answer,
                    :explanation, :difficulty, :points, :active,
                    :category_id, :grade_id

      index do
        selectable_column
        id_column
        column :content
        column :question_type
        column :difficulty
        column :points
        column :category
        column :grade
        column :active
        actions
      end

      filter :category
      filter :grade
      filter :question_type
      filter :difficulty
      filter :active

      form do |f|
        f.inputs do
          f.input :category
          f.input :grade
          f.input :content
          f.input :question_type, as: :select, collection: Question.question_types.keys
          f.input :options, as: :text, hint: "JSON array, e.g., ['A', 'B', 'C', 'D']"
          f.input :correct_answer
          f.input :explanation
          f.input :difficulty, as: :select, collection: Question.difficulties.keys
          f.input :points
          f.input :active
        end
        f.actions
      end
    end
    ```

11. **Register `app/admin/tests.rb`**
    ```ruby
    ActiveAdmin.register Test do
      permit_params :title, :description, :grade_id, :time_limit_minutes,
                    :passing_score, :active, question_ids: []

      index do
        selectable_column
        id_column
        column :title
        column :grade
        column :time_limit_minutes
        column :active
        actions
      end

      filter :grade
      filter :active

      form do |f|
        f.inputs do
          f.input :title
          f.input :description
          f.input :grade
          f.input :time_limit_minutes
          f.input :passing_score
          f.input :active
          f.input :questions, as: :check_boxes, collection: Question.active
        end
        f.actions
      end
    end
    ```

12. **Register `app/admin/submissions.rb`** (read-heavy)
    ```ruby
    ActiveAdmin.register Submission do
      actions :index, :show

      index do
        selectable_column
        id_column
        column :user
        column :test
        column :score
        column :status
        column :started_at
        column :completed_at
      end

      filter :user
      filter :test
      filter :status
      filter :created_at

      show do
        attributes_table do
          row :user
          row :test
          row :score
          row :status
          row :started_at
          row :completed_at
        end

        panel "Answers" do
          table_for submission.answers do
            column :question
            column :selected_answer
            column :is_correct
            column :points_earned
          end
        end
      end
    end
    ```

13. **Precompile assets and verify**
    ```bash
    docker-compose exec app bin/rails assets:precompile
    ```
    Access `/admin`, login with seeded admin user, verify all resources load.

## Todo List

- [ ] Add `activeadmin` and `sassc-rails` gems
- [ ] Run `rails generate active_admin:install --user_class=User`
- [ ] Configure `config/initializers/active_admin.rb`
- [ ] Add `authenticate_active_admin_user!` to ApplicationController
- [ ] Update `config/routes.rb` with devise_for and ActiveAdmin.routes
- [ ] Customize `app/admin/dashboard.rb` with education stats
- [ ] Register `app/admin/users.rb` with role management
- [ ] Register `app/admin/categories.rb`
- [ ] Register `app/admin/grades.rb`
- [ ] Register `app/admin/questions.rb` with JSON options handling
- [ ] Register `app/admin/tests.rb` with question associations
- [ ] Register `app/admin/submissions.rb` (read-only)
- [ ] Run `rails assets:precompile`
- [ ] Test admin login with seeded admin user
- [ ] Verify CRUD operations on all resources

## Success Criteria

- `/admin` loads ActiveAdmin login page
- Admin user can log in with email/password
- Dashboard displays correct statistics
- All resources (Users, Categories, Grades, Questions, Tests, Submissions) have working index/show pages
- Questions can be created with JSON options
- Tests can be associated with multiple questions
- Non-admin users are redirected away from `/admin`
- Assets compile without errors

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Asset compilation failure | Medium | High | Ensure Sprockets is configured; check `sassc-rails` |
| Devise route conflict with API auth | Medium | Medium | Keep Devise routes separate from API namespace |
| Authorization bypass | Low | High | Test role checks thoroughly; never skip `authenticate_user!` |
| JSON options input not parsed | Medium | Medium | Add custom parser in form or use JSON editor |

## Security Considerations

- Admin panel must always check authentication AND authorization
- Password fields should not be logged or displayed in index
- Mass assignment protected via `permit_params`
- Admin sessions should have reasonable timeout (Devise default is fine)
- Consider adding `http_basic` as additional layer for `/admin` in production

## Next Steps

- Proceed to [Phase 6: Admin Features](./phase-06-admin-features.md) for deeper customizations
- Parallel: [Phase 4: JWT Authentication](./phase-04-jwt-authentication.md) can start once User model exists
