---
title: "Phase 4: JWT Authentication"
description: "Configure devise-jwt, API auth endpoints, CORS, and token revocation via denylist"
status: pending
priority: P1
effort: 4h
dependencies: [phase-02-database-models]
created: 2026-06-03
---

# Phase 4: JWT Authentication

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
| **Description** | Set up JWT-based authentication for the API using devise-jwt with denylist revocation. Configure CORS for frontend SPA access. Implement login, refresh, and logout endpoints under `/api/v1/auth/`. |

## Key Insights

- **Denylist revocation**: Store revoked JWTs in `jwt_denylist` table. On each request, check if token is in denylist. Simple and stateless enough for this scale.
- **Separate auth from Devise default**: API auth uses JWT (stateless), Admin uses Devise sessions (stateful). Both share the `User` model but use different authentication mechanisms.
- **CORS is critical**: The frontend SPA runs on a different origin. `rack-cors` must allow credentials and specific headers for JWT to work.
- **JTI claim**: Each JWT contains a `jti` (JWT ID). The denylist stores this JTI with expiration. Token refresh issues a new JWT with new JTI.
- **No registration via API**: For this education platform, accounts are created by teachers/admins. API only supports login/logout/refresh.

## Requirements

### Functional Requirements
- `POST /api/v1/auth/login` — Accept email/password, return JWT access token
- `POST /api/v1/auth/refresh` — Accept valid JWT, return new JWT (extend session)
- `DELETE /api/v1/auth/logout` — Revoke current JWT (add to denylist)
- All API endpoints (except login) require valid JWT in `Authorization: Bearer <token>` header
- CORS allows frontend origin with credentials

### Non-Functional Requirements
- Access token TTL: 24 hours (education context — students may take long tests)
- Refresh token TTL: 7 days
- Denylist entries auto-expire (cleaned by TTL or background job)
- CORS preflight requests handled efficiently

## Architecture

```
SPA Frontend → CORS → /api/v1/auth/login → Devise-JWT → JWT Token
                                    ↓
                           Authorization: Bearer <token>
                                    ↓
                           /api/v1/* (protected)
                                    ↓
                           JWT Denylist Check → Allow/Deny
```

## Related Code Files

### Files to Create
| File | Purpose |
|------|---------|
| `app/models/jwt_denylist.rb` | Stores revoked token JTIs |
| `app/controllers/api/v1/base_controller.rb` | API base with JWT auth |
| `app/controllers/api/v1/auth_controller.rb` | Login, refresh, logout |

### Files to Modify
| File | Change |
|------|--------|
| `Gemfile` | Add `devise-jwt`, `rack-cors` |
| `app/models/user.rb` | Add `:jwt_authenticatable` with denylist |
| `config/initializers/devise.rb` | JWT secret, dispatch/request handlers |
| `config/initializers/cors.rb` | Allow frontend origin |
| `config/routes.rb` | API auth routes |

## Implementation Steps

1. **Add gems**
   ```ruby
   gem 'devise-jwt'
   gem 'rack-cors'
   ```
   Run `bundle install`.

2. **Create JWT Denylist model**
   ```bash
   rails generate model JwtDenylist jti:string exp:datetime
   ```
   Add index on `jti` (unique).
   Migration:
   ```ruby
   create_table :jwt_denylists do |t|
     t.string :jti, null: false
     t.datetime :exp, null: false
     t.timestamps
   end
   add_index :jwt_denylists, :jti, unique: true
   ```

   Model:
   ```ruby
   class JwtDenylist < ApplicationRecord
     include Devise::JWT::RevocationStrategies::Denylist
     self.table_name = 'jwt_denylists'
   end
   ```

3. **Update `app/models/user.rb`**
   ```ruby
   class User < ApplicationRecord
     devise :database_authenticatable, :registerable,
            :recoverable, :rememberable, :validatable,
            :jwt_authenticatable, jwt_revocation_strategy: JwtDenylist

     enum role: { student: 0, teacher: 1, admin: 2 }
     has_many :submissions, dependent: :destroy
     validates :name, presence: true
   end
   ```

4. **Configure `config/initializers/devise.rb`**
   ```ruby
   config.jwt do |jwt|
     jwt.secret = ENV['DEVISE_JWT_SECRET_KEY'] || Rails.application.credentials.secret_key_base
     jwt.dispatch_requests = [
       ['POST', %r{^/api/v1/auth/login$}]
     ]
     jwt.revocation_requests = [
       ['DELETE', %r{^/api/v1/auth/logout$}]
     ]
     jwt.expiration_time = 24.hours.to_i
   end
   ```

5. **Create `config/initializers/cors.rb`**
   ```ruby
   Rails.application.config.middleware.insert_before 0, Rack::Cors do
     allow do
       origins ENV.fetch('FRONTEND_URL', 'http://localhost:3001')
       resource '*',
         headers: :any,
         methods: [:get, :post, :put, :patch, :delete, :options],
         expose: ['Authorization'],
         credentials: true
     end
   end
   ```

6. **Create `app/controllers/api/v1/base_controller.rb`**
   ```ruby
   module Api
     module V1
       class BaseController < ActionController::API
         before_action :authenticate_user!

         private

         def render_jsonapi_response(resource)
           if resource.errors.empty?
             render json: resource
           else
             render json: { errors: resource.errors }, status: :unprocessable_entity
           end
         end
       end
     end
   end
   ```

7. **Create `app/controllers/api/v1/auth_controller.rb`**
   ```ruby
   module Api
     module V1
       class AuthController < ActionController::API
         # Skip JWT auth for login
         skip_before_action :authenticate_user!, only: [:login]

         def login
           user = User.find_for_database_authentication(email: params[:email])
           if user&.valid_password?(params[:password])
             token = Warden::JWTAuth::UserEncoder.new.call(user, :user, nil).first
             render json: {
               token: token,
               user: {
                 id: user.id,
                 email: user.email,
                 name: user.name,
                 role: user.role
               }
             }
           else
             render json: { error: 'Invalid email or password' }, status: :unauthorized
           end
         end

         def refresh
           # Devise-jwt auto-refreshes on each request if configured
           # Or issue new token explicitly:
           token = Warden::JWTAuth::UserEncoder.new.call(current_user, :user, nil).first
           render json: { token: token }
         end

         def logout
           # Devise-jwt handles revocation via revocation_requests config
           # But we can also do it explicitly:
           jwt_payload = Warden::JWTAuth::TokenDecoder.new.call(request.headers['Authorization']&.split(' ')&.last)
           JwtDenylist.create!(jti: jwt_payload['jti'], exp: Time.at(jwt_payload['exp']))
           head :no_content
         end
       end
     end
   end
   ```

   **Alternative simpler approach** using Devise's built-in JWT controllers:
   ```ruby
   # Instead of custom auth_controller, use Devise's session controller
   # and configure dispatch/revocation requests in devise.rb
   ```
   The custom controller above gives more control over response format.

8. **Update `config/routes.rb`**
   ```ruby
   Rails.application.routes.draw do
     devise_for :users
     ActiveAdmin.routes(self)

     namespace :api do
       namespace :v1 do
         post 'auth/login', to: 'auth#login'
         post 'auth/refresh', to: 'auth#refresh'
         delete 'auth/logout', to: 'auth#logout'
       end
     end
   end
   ```

9. **Add `DEVISE_JWT_SECRET_KEY` to `.env.example`**
   ```
   DEVISE_JWT_SECRET_KEY=your-secret-key-here-change-in-production
   FRONTEND_URL=http://localhost:3001
   ```

10. **Test JWT flow**
    ```bash
    # Login
    curl -X POST http://localhost:3000/api/v1/auth/login \
      -H "Content-Type: application/json" \
      -d '{"email":"admin@example.com","password":"password"}'

    # Access protected endpoint (after Phase 5)
    curl http://localhost:3000/api/v1/tests \
      -H "Authorization: Bearer <token>"

    # Logout
    curl -X DELETE http://localhost:3000/api/v1/auth/logout \
      -H "Authorization: Bearer <token>"
    ```

## Todo List

- [ ] Add `devise-jwt` and `rack-cors` gems
- [ ] Generate JwtDenylist model and migration
- [ ] Run JwtDenylist migration
- [ ] Update User model with `:jwt_authenticatable`
- [ ] Configure `config/initializers/devise.rb` with JWT settings
- [ ] Create `config/initializers/cors.rb`
- [ ] Create `app/controllers/api/v1/base_controller.rb`
- [ ] Create `app/controllers/api/v1/auth_controller.rb`
- [ ] Update `config/routes.rb` with API auth routes
- [ ] Add JWT secret and FRONTEND_URL to `.env.example`
- [ ] Test login endpoint returns JWT token
- [ ] Test logout revokes token
- [ ] Test CORS preflight requests

## Success Criteria

- `POST /api/v1/auth/login` returns JWT token for valid credentials
- `POST /api/v1/auth/login` returns 401 for invalid credentials
- `DELETE /api/v1/auth/logout` adds token to denylist
- Denylisted token returns 401 on subsequent requests
- CORS headers present on API responses
- Frontend origin can make authenticated requests
- Admin session auth still works independently at `/admin`

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| devise-jwt Rails 7.1+ incompatibility | Medium | High | Pin Rails version; test thoroughly; have custom JWT fallback plan |
| JWT secret exposed | Low | Critical | Use env var; never commit secrets |
| CORS misconfiguration blocks frontend | Medium | Medium | Test with actual frontend origin; allow credentials |
| Token too short for long tests | Medium | Medium | Set 24h expiration; implement refresh |
| Denylist table grows unbounded | Low | Medium | Add periodic cleanup job; entries have TTL |

## Security Considerations

- JWT secret must be strong and rotated periodically in production
- Use HTTPS in production (JWT in Authorization header is sensitive)
- Denylist prevents replay of logged-out tokens until expiration
- No sensitive data in JWT payload (only user ID and JTI)
- CORS `origins` must be explicit in production (no wildcard with credentials)
- Rate limit login endpoint to prevent brute force

## Next Steps

- Proceed to [Phase 5: API Endpoints](./phase-05-api-endpoints.md)
- Phase 5 builds on the JWT auth and BaseController established here
