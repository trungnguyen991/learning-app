---
title: "Phase 6: Admin Features"
description: "Deep ActiveAdmin customizations for the education domain: reports, bulk actions, and advanced filtering"
status: pending
priority: P2
effort: 4h
dependencies: [phase-03-activeadmin-setup]
created: 2026-06-03
---

# Phase 6: Admin Features

## Context Links

- [Brainstorm Report](../brainstorm-dual-mode-rails-education-platform.md)
- [Plan Overview](./plan.md)
- Previous: [Phase 3: ActiveAdmin Setup](./phase-03-activeadmin-setup.md)

## Overview

| Field | Value |
|-------|-------|
| **Priority** | P2 |
| **Status** | pending |
| **Effort** | 4h |
| **Description** | Enhance ActiveAdmin with education-domain customizations: student performance reports, test result analytics, bulk question import, advanced filtering, and custom actions. This phase makes the admin panel truly useful for teachers. |

## Key Insights

- **Teachers need insights**: Beyond CRUD, teachers want to see how students perform on tests, which questions are hardest, and class-level statistics.
- **Bulk import**: Teachers will create many questions. A CSV/Excel import feature saves significant time.
- **Test preview**: Before publishing a test, teachers should be able to preview it as a student would see it.
- **Submission grading**: For subjective questions (future), teachers may need to manually grade. For MVP, all questions are auto-graded.
- **Scoped access**: Teachers should only see their own questions/tests, while admins see everything.

## Requirements

### Functional Requirements
- Dashboard shows: total students, average scores per test, hardest questions
- Questions index has advanced filters (by category, grade, difficulty, type, active status)
- Tests index shows question count and total points
- Submissions index filters by test, student, status, date range
- Bulk activate/deactivate questions
- CSV export of submissions for a test
- Test preview page (student view simulation)

### Non-Functional Requirements
- Custom pages load within 2 seconds
- CSV export handles up to 1000 records
- Filters are composable (AND logic)

## Architecture

```
ActiveAdmin Customizations
├── Dashboard (enhanced stats)
├── Questions (bulk actions, filters)
├── Tests (preview action, question count)
├── Submissions (date filters, CSV export)
└── Custom Pages
    ├── Student Performance Report
    └── Test Analytics
```

## Related Code Files

### Files to Create
| File | Purpose |
|------|---------|
| `app/admin/reports.rb` | Custom report pages |
| `app/services/csv_export_service.rb` | CSV generation |
| `app/services/question_import_service.rb` | Bulk import logic |
| `app/views/admin/tests/preview.html.erb` | Test preview template |

### Files to Modify
| File | Change |
|------|--------|
| `app/admin/dashboard.rb` | Add charts and stats |
| `app/admin/questions.rb` | Add bulk actions, scope filters |
| `app/admin/tests.rb` | Add preview action, computed columns |
| `app/admin/submissions.rb` | Add CSV export, date filters |
| `app/admin/users.rb` | Add role-based scoping |

## Implementation Steps

1. **Enhance Dashboard (`app/admin/dashboard.rb`)**
   ```ruby
   ActiveAdmin.register_page "Dashboard" do
     menu priority: 1

     content do
       columns do
         column do
           panel "Quick Stats" do
             ul do
               li "Total Students: #{User.student.count}"
               li "Total Teachers: #{User.teacher.count}"
               li "Total Questions: #{Question.count}"
               li "Active Tests: #{Test.active.count}"
               li "Total Submissions: #{Submission.count}"
               li "In Progress: #{Submission.in_progress.count}"
             end
           end
         end

         column do
           panel "Recent Activity" do
             table_for Submission.order(created_at: :desc).limit(5) do
               column("Student") { |s| s.user.name }
               column("Test") { |s| s.test.title }
               column("Score") { |s| "#{s.score}/#{s.test.questions.sum(:points)}" }
               column("Status") { |s| status_tag s.status }
             end
           end
         end
       end

       columns do
         column do
           panel "Test Performance" do
             table_for Test.active.limit(10) do
               column :title
               column("Attempts") { |t| t.submissions.count }
               column("Avg Score") { |t|
                 avg = t.submissions.completed.average(:score)
                 avg ? "#{avg.round(1)}/#{t.questions.sum(:points)}" : "N/A"
               }
               column("Pass Rate") { |t|
                 completed = t.submissions.completed.count
                 passed = t.submissions.completed.where("score >= ?", t.passing_score).count
                 completed > 0 ? "#{(passed.to_f / completed * 100).round(1)}%" : "N/A"
               }
             end
           end
         end
       end
     end
   end
   ```

2. **Enhance Questions (`app/admin/questions.rb`)**
   ```ruby
   ActiveAdmin.register Question do
     permit_params :content, :question_type, :options, :correct_answer,
                   :explanation, :difficulty, :points, :active,
                   :category_id, :grade_id

     scope :all, default: true
     scope :active
     scope :inactive
     scope :easy
     scope :medium
     scope :hard

     filter :category
     filter :grade
     filter :question_type, as: :select, collection: Question.question_types
     filter :difficulty, as: :select, collection: Question.difficulties
     filter :active, as: :boolean
     filter :points
     filter :created_at

     index do
       selectable_column
       id_column
       column :content do |q| q.content.truncate(50) end
       column :question_type
       column :difficulty
       column :points
       column :category
       column :grade
       column :active
       actions
     end

     batch_action :activate do |ids|
       Question.where(id: ids).update_all(active: true)
       redirect_to collection_path, alert: "Questions activated"
     end

     batch_action :deactivate do |ids|
       Question.where(id: ids).update_all(active: false)
       redirect_to collection_path, alert: "Questions deactivated"
     end

     show do
       attributes_table do
         row :content
         row :question_type
         row :options do |q| pre q.options.inspect end
         row :correct_answer
         row :explanation
         row :difficulty
         row :points
         row :category
         row :grade
         row :active
       end
     end
   end
   ```

3. **Enhance Tests (`app/admin/tests.rb`)**
   ```ruby
   ActiveAdmin.register Test do
     permit_params :title, :description, :grade_id, :time_limit_minutes,
                   :passing_score, :active, question_ids: []

     index do
       selectable_column
       id_column
       column :title
       column :grade
       column("Questions") { |t| t.questions.count }
       column("Total Points") { |t| t.questions.sum(:points) }
       column :time_limit_minutes
       column :passing_score
       column :active
       actions
     end

     member_action :preview, method: :get do
       @test = Test.find(params[:id])
       @questions = @test.questions.order('test_questions.order')
       render 'admin/tests/preview'
     end

     action_item :preview, only: :show do
       link_to "Preview as Student", preview_admin_test_path(test)
     end

     filter :grade
     filter :active
     filter :created_at
   end
   ```

   Create `app/views/admin/tests/preview.html.erb`:
   ```erb
   <h2>Preview: <%= @test.title %></h2>
   <p>Time Limit: <%= @test.time_limit_minutes || "Unlimited" %> minutes</p>
   <p>Total Questions: <%= @questions.count %></p>

   <% @questions.each_with_index do |question, index| %>
     <div class="question-preview" style="margin: 20px 0; padding: 15px; border: 1px solid #ddd;">
       <p><strong>Question <%= index + 1 %>:</strong> <%= question.content %></p>
       <p><em>Type:</em> <%= question.question_type %> | <em>Points:</em> <%= question.points %></p>
       <% if question.options.present? %>
         <ul>
           <% JSON.parse(question.options).each do |option| %>
             <li><%= option %></li>
           <% end %>
         </ul>
       <% end %>
     </div>
   <% end %>
   ```

4. **Enhance Submissions (`app/admin/submissions.rb`)**
   ```ruby
   ActiveAdmin.register Submission do
     actions :index, :show

     index do
       selectable_column
       id_column
       column :user
       column :test
       column :score
       column("Max Score") { |s| s.test.questions.sum(:points) }
       column :status do |s| status_tag s.status end
       column :started_at
       column :completed_at
       column("Duration") { |s|
         s.completed_at && s.started_at ? "#{(s.completed_at - s.started_at).to_i / 60} min" : "N/A"
       }
     end

     filter :user
     filter :test
     filter :status, as: :select, collection: Submission.statuses
     filter :started_at
     filter :completed_at
     filter :score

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
         table_for submission.answers.includes(:question) do
           column :question do |a| a.question.content.truncate(40) end
           column :selected_answer
           column :is_correct do |a| status_tag(a.is_correct ? "Yes" : "No", class: a.is_correct ? "ok" : "error") end
           column :points_earned
         end
       end
     end

     collection_action :export_csv, method: :get do
       test = Test.find(params[:test_id]) if params[:test_id].present?
       submissions = test ? test.submissions : Submission.all
       submissions = submissions.where(created_at: params[:start_date]..params[:end_date]) if params[:start_date].present?

       csv = CSV.generate do |csv_row|
         csv_row << ["Student", "Test", "Score", "Max Score", "Status", "Started", "Completed"]
         submissions.find_each do |s|
           csv_row << [s.user.name, s.test.title, s.score, s.test.questions.sum(:points), s.status, s.started_at, s.completed_at]
         end
       end

       send_data csv, filename: "submissions-#{Date.current}.csv", type: "text/csv"
     end
   end
   ```

5. **Create Question Import Service**
   `app/services/question_import_service.rb`:
   ```ruby
   class QuestionImportService
     def self.import_from_csv(file, creator_id)
       require 'csv'
       results = { created: 0, errors: [] }

       CSV.foreach(file.path, headers: true) do |row|
         category = Category.find_or_create_by(name: row['category'])
         grade = Grade.find_or_create_by(name: row['grade'])

         question = Question.new(
           content: row['content'],
           question_type: row['question_type'],
           options: row['options'].present? ? JSON.parse(row['options']) : nil,
           correct_answer: row['correct_answer'],
           explanation: row['explanation'],
           difficulty: row['difficulty'],
           points: row['points'] || 1,
           category: category,
           grade: grade,
           created_by: creator_id,
           active: true
         )

         if question.save
           results[:created] += 1
         else
           results[:errors] << "Row #{row['content']&.truncate(30)}: #{question.errors.full_messages.join(', ')}"
         end
       end

       results
     end
   end
   ```

   Add to `app/admin/questions.rb`:
   ```ruby
   collection_action :import, method: :get do
     render 'admin/questions/import'
   end

   collection_action :do_import, method: :post do
     if params[:csv_file].present?
       result = QuestionImportService.import_from_csv(params[:csv_file], current_user.id)
       redirect_to admin_questions_path, notice: "Imported #{result[:created]} questions. #{result[:errors].size} errors."
     else
       redirect_to import_admin_questions_path, alert: "Please upload a CSV file"
     end
   end

   action_item :import, only: :index do
     link_to "Import from CSV", import_admin_questions_path
   end
   ```

## Todo List

- [ ] Enhance dashboard with test performance stats
- [ ] Add scopes to Questions (active, inactive, easy, medium, hard)
- [ ] Add batch actions to Questions (activate/deactivate)
- [ ] Add computed columns to Tests (question count, total points)
- [ ] Create test preview page and action
- [ ] Add duration column to Submissions index
- [ ] Add CSV export action to Submissions
- [ ] Create QuestionImportService for bulk CSV import
- [ ] Add CSV import UI to Questions
- [ ] Add date range filters to Submissions
- [ ] Test all custom actions and pages

## Success Criteria

- Dashboard displays test performance metrics
- Questions can be bulk activated/deactivated
- Test preview shows student-facing view
- Submissions can be filtered by date range and exported to CSV
- CSV import creates questions with proper associations
- All custom pages load within 2 seconds
- Status tags use consistent colors (green=ok, red=error)

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| CSV import with malformed data | Medium | Medium | Validate each row; report errors without stopping |
| Preview page exposes correct answers | Low | High | Do NOT show correct_answer in preview |
| CSV export timeout on large datasets | Low | Medium | Use `find_each` (batch); limit date range |
| N+1 queries on dashboard | Medium | Medium | Preload associations; add counter caches if needed |

## Security Considerations

- CSV import must validate all inputs (prevent injection)
- Only admin/teacher can import questions
- CSV export should not include sensitive user data beyond name
- Preview page must not reveal correct answers
- Bulk actions should have confirmation for destructive operations

## Next Steps

- Proceed to [Phase 7: Tests](./phase-07-tests.md) to write comprehensive test coverage
- Consider adding charts (e.g., Chartkick) to dashboard in future iteration
