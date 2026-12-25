# Agent Instructions for groceries_features_results

This is a Rails dashboard application that receives, stores, and displays test results from the `groceries_features` test suite.

---

## Agent operating rules

Extends the monorepo root `AGENTS.md` (`../AGENTS.md` when repos share a parent folder). See root **read vs write scope** and **task types**.

### Priority

1. User's latest request
2. Active spec — constrains **writes** for spec execution
3. Root `AGENTS.md` and this file

### Writes

- Smallest correct diff; only files required by the task or spec
- Do not run migrations unless asked; suggest migration content in chat instead

### Reads

- Read this repository and `/specs/` as needed without asking first
- Ask before unrelated repos or credential files

### Spec execution

- Modify only spec-listed files
- Read whatever is needed to implement, test (`rspec`), and lint (`rubocop`)

---

## Commands

### Environment Setup
- `bundle install` - Install Ruby dependencies.
- `bin/setup` - Initial project setup.

### Development & Database
- `rails server` - Start the development server.
- `rails db:migrate` - Run database migrations.
- `rails db:rollback` - Rollback last migration.
- `rails db:schema:load` - Load schema from `schema.rb`.
- `rails console` - Start interactive Rails console.

### Testing
- `rspec` - Run all tests.
- `rspec spec/path/to/spec.rb` - Run a specific spec file.
- `rspec spec/path/to/spec.rb:42` - Run a single test at a specific line.

### Linting
- `bundle exec rubocop` - Run RuboCop linting.
- `bundle exec rubocop -a` - Auto-fix safe linting issues.

## Tech Stack
- **Ruby:** 3.4.8
- **Rails:** 8.1+
- **Database:** PostgreSQL
- **Auth:** Devise (email/password + token-based API auth)
- **Frontend:** ERB templates, Sprockets, Sass, CoffeeScript, Turbolinks
- **Linting:** RuboCop, RuboCop-Rails

## Project Structure

```
app/
├── controllers/
│   ├── api/
│   │   ├── base_controller.rb        # Token auth, 5-minute expiration
│   │   ├── features_controller.rb    # POST /api/features.json
│   │   ├── results_controller.rb     # POST /api/results.json
│   │   └── sessions_controller.rb    # POST /sign-in, DELETE /sign-out
│   ├── features_controller.rb        # Web UI: list all features
│   ├── results_controller.rb         # Web UI: results per feature
│   ├── test_runs_controller.rb       # Web UI: test run history
│   └── home_controller.rb            # Landing page
├── models/
│   ├── feature.rb                    # rspec_id, description; has_many :results
│   ├── result.rb                     # passed, duration, exception, environment, test_run
│   └── user.rb                       # Devise auth + token management
└── views/                            # ERB templates for web dashboard
```

## Data Model

- **Feature** — represents a single test case. Fields: `rspec_id` (string, unique), `description` (string). Has many results.
- **Result** — a single test execution. Fields: `feature_id` (FK), `passed` (boolean), `duration` (float), `exception` (string), `environment` (string, default: "development"), `test_run` (string, timestamp grouping).
- **User** — Devise authentication. Fields: `email`, `encrypted_password`, `auth_token`, `token_created_at`.

## API

### Authentication
- `POST /api/sign-in.json` — authenticate with email/password, returns `auth_token`.
- `DELETE /api/sign-out.json` — invalidate token.
- All API endpoints require `Authorization: Token token=<auth_token>` header.
- Tokens expire after 5 minutes.

### Endpoints
- `POST /api/features.json` — create or find a feature by `rspec_id`.
- `POST /api/results.json` — submit a test result for a feature.

## Code Style Guidelines

### General Ruby/Rails
- **Indentation:** 2 spaces.
- **Naming:** `snake_case` for methods and variables; `CamelCase` for classes and modules.
- **Frozen String Literals:** Always include `# frozen_string_literal: true`.
- **Strings:** Prefer double quotes.
- **Parameters:** Use `params.expect()` for strong parameters.
- **Status Codes:** Use descriptive symbols (`:created`, `:unauthorized`, `:unprocessable_entity`).

### Models
- Use scopes for common queries (e.g., `scope :passing, -> { where(passed: true) }`).
- Use `dependent: :destroy` on parent associations.
- Default ordering via `default_scope` where appropriate.

### Controllers
- API controllers inherit from `Api::BaseController` (token auth).
- Web controllers are standard Rails controllers.
- Keep controllers thin; push logic into models.

## Guardrails
- **No Direct Migrations:** Do not run migrations unless specifically asked. Suggest migration content instead.
- **Token Security:** API tokens expire after 5 minutes. Do not extend this without discussion.

## Code Review Checklist
- RuboCop compliance.
- Tests written for new functionality.
- Strong parameters used (`params.expect`).
- Proper HTTP status codes.
- API controllers inherit from `Api::BaseController`.
- Database queries are efficient.