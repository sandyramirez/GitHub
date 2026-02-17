# CLAUDE.md

This file provides guidance for AI assistants working on this codebase.

## Project Overview

This is a Ruby on Rails 3.2.2 learning/practice application named **GitHub** (module name: `GitHub::Application`). The project demonstrates basic Rails MVC patterns and was developed as an educational exercise. Much of the naming uses Spanish conventions (e.g., `paginas`, `usuario`, `hola_mundo`).

The application root is in the `GitHub/` subdirectory of the repository.

## Technology Stack

| Component | Technology |
|-----------|------------|
| Framework | Ruby on Rails 3.2.2 |
| Database | SQLite3 (all environments) |
| Asset Pipeline | Sprockets (via Rails) |
| JavaScript | jQuery + CoffeeScript |
| CSS | SCSS (Sass) |
| Testing | Rails built-in (ActionController::TestCase, ActiveSupport::TestCase) |
| Session | Cookie store (`_GitHub_session`) |

## Repository Structure

```
/home/user/GitHub/
├── CLAUDE.md               # This file
├── README                  # Empty top-level readme
└── GitHub/                 # Rails application root
    ├── Gemfile             # Ruby gem dependencies
    ├── Gemfile.lock        # Locked dependency versions
    ├── Rakefile            # Rake task loader
    ├── config.ru           # Rack entrypoint
    ├── app/
    │   ├── assets/
    │   │   ├── images/         # Static images
    │   │   ├── javascripts/    # CoffeeScript per-controller files + application.js manifest
    │   │   └── stylesheets/    # SCSS per-controller files + application.css manifest
    │   ├── controllers/        # Rails controllers (inheriting ApplicationController)
    │   ├── helpers/            # View helpers (one per controller)
    │   ├── mailers/            # Action Mailer classes (currently empty)
    │   ├── models/             # ActiveRecord models (currently empty)
    │   └── views/
    │       ├── layouts/
    │       │   └── application.html.erb   # Root layout template
    │       ├── hola_mundo/
    │       ├── paginas/
    │       ├── qr_code/
    │       ├── uno_mas/
    │       └── usuario/
    ├── config/
    │   ├── application.rb      # App-wide configuration
    │   ├── boot.rb             # Bundler setup
    │   ├── database.yml        # SQLite3 config for dev/test/production
    │   ├── environment.rb      # Environment loader
    │   ├── routes.rb           # URL routing
    │   ├── environments/       # Per-environment config (development, test, production)
    │   ├── initializers/       # Auto-loaded initializer files
    │   └── locales/en.yml      # I18n locale file
    ├── db/
    │   └── seeds.rb            # Database seed data (currently empty)
    ├── doc/
    ├── lib/
    │   └── tasks/              # Custom Rake tasks
    ├── log/                    # Log files (.gitignored)
    ├── public/                 # Static files served directly
    ├── script/
    │   └── rails               # Rails CLI script
    ├── test/
    │   ├── test_helper.rb      # Test configuration and base class
    │   ├── fixtures/           # Test fixture data (currently empty)
    │   ├── functional/         # Controller tests (ActionController::TestCase)
    │   ├── integration/        # Integration tests (currently empty)
    │   ├── performance/        # Performance tests (browsing_test.rb)
    │   └── unit/
    │       └── helpers/        # Helper unit tests
    └── vendor/
        ├── assets/             # Third-party asset files
        └── plugins/            # Rails plugins (legacy; prefer gems)
```

## Controllers and Routes

Active routes (defined in `config/routes.rb`):

| Route | Controller#Action | Description |
|-------|-------------------|-------------|
| GET /usuario/new | `usuario#new` | New user form |
| GET /usuario/edit | `usuario#edit` | Edit user form |
| GET /usuario/del | `usuario#del` | Delete user page |
| GET /qr_code/index | `qr_code#index` | QR code listing |
| GET /qr_code/modificar | `qr_code#modificar` | Modify QR code |
| GET /paginas/home | `paginas#home` | Homepage |
| GET /paginas/galeria | `paginas#galeria` | Gallery page |
| GET /uno_mas/conctatos | `uno_mas#conctatos` | Contacts page (note: typo in action name) |
| GET /hola_mundo/index | `hola_mundo#index` | Hello world page |

**Controllers without routes** (present in `app/controllers/` but not in routes): `caballo`, `gallo`, `gato`, `perro`, `rata` — these are placeholder/practice controllers generated during development.

All controllers inherit from `ApplicationController < ActionController::Base`, which enables CSRF protection via `protect_from_forgery`.

## Development Workflows

### Setup

```bash
cd GitHub
bundle install
rake db:create
rake db:migrate
```

### Running the Application

```bash
cd GitHub
rails server          # Starts WEBrick on http://localhost:3000
rails server -p 4000  # Custom port
```

### Running Tests

```bash
cd GitHub
rake test                         # Run all tests
rake test:functional              # Controller tests only
rake test:units                   # Unit tests only
rake test:integration             # Integration tests only
```

Individual test files can be run with:
```bash
ruby -Itest test/functional/paginas_controller_test.rb
```

### Database Tasks

```bash
rake db:create     # Create database files
rake db:migrate    # Run pending migrations
rake db:seed       # Load seed data
rake db:reset      # Drop, create, migrate, and seed
rake db:schema:dump  # Dump current schema
```

### Asset Pipeline

```bash
rake assets:precompile   # Precompile assets for production
rake assets:clean        # Remove compiled assets
```

### Rails Console and Debugging

```bash
rails console             # Interactive console (development)
rails console production  # Production environment console
rails console --sandbox   # Rollback all changes on exit
rails dbconsole           # Direct database CLI access
rake routes               # List all defined routes
```

## Conventions and Code Style

### Naming Conventions (Mixed Spanish/English)

This project uses a blend of Spanish and English naming:

- Controllers use Spanish nouns: `paginas`, `usuario`, `hola_mundo`, `uno_mas`, `qr_code`
- Action names follow Rails conventions but may use Spanish: `home`, `galeria`, `new`, `edit`, `del`, `modificar`, `conctatos`
- Note: `conctatos` in `UnoMasController` is a typo for `contactos` — preserve this to avoid breaking existing routes
- File naming follows Rails snake_case conventions: `hola_mundo_controller.rb`, `qr_code_controller.rb`

### Controller Conventions

- All controllers inherit from `ApplicationController`
- CSRF protection is enabled globally via `protect_from_forgery`
- Empty action methods are valid — Rails renders the corresponding view template by convention
- Controller names use snake_case; class names use CamelCase: `QrCodeController`, `UnoMasController`

### View Conventions

- Views use `.html.erb` extension with eRuby templating
- All views share the single layout at `app/views/layouts/application.html.erb`
- Layout includes: CSRF meta tags, stylesheet and JavaScript includes, and a `yield` for page content
- Per-controller CoffeeScript (`.js.coffee`) and SCSS (`.css.scss`) files exist for each controller

### Asset Pipeline Conventions

- `application.js` uses `require_tree .` — all `.js.coffee` files in the directory are included
- `application.css` uses `require_tree .` — all `.css.scss` files in the directory are included
- Add new per-controller JS/CSS files using the generator (they are created automatically with `rails generate controller`)
- jQuery and jquery_ujs are required globally

### Test Conventions

- Functional tests use `ActionController::TestCase`
- Tests assert HTTP response codes with `assert_response :success`
- Helper unit tests exist under `test/unit/helpers/`
- Test database is separate (`db/test.sqlite3`) and wiped between runs
- The test environment disables CSRF protection (`allow_forgery_protection = false`)

### Database Conventions

- SQLite3 for all environments (development, test, production)
- Database files are `.gitignore`d (`/db/*.sqlite3`)
- No migrations currently exist (empty schema); the `db/` directory contains only `seeds.rb`
- Mass assignment sanitization is set to `:strict` in development and test environments

## Key Configuration Notes

### Secret Token

The `config/initializers/secret_token.rb` file contains the application's secret token hardcoded. This is a known security concern — in production environments, this should be moved to an environment variable.

### Session Configuration

Sessions use the cookie store with key `_GitHub_session` (configured in `config/initializers/session_store.rb`).

### JSON Wrapping

Parameter wrapping for JSON requests is enabled (configured in `config/initializers/wrap_parameters.rb`). Root element in JSON responses is disabled by default.

### I18n

Locale is set to English (`:en`). The locale file at `config/locales/en.yml` currently only defines `hello: "Hello world"`.

## Adding New Features

### Adding a New Controller

```bash
rails generate controller ControllerName action1 action2
```

This creates:
- `app/controllers/controller_name_controller.rb`
- `app/views/controller_name/action1.html.erb`, etc.
- `app/helpers/controller_name_helper.rb`
- `app/assets/javascripts/controller_name.js.coffee`
- `app/assets/stylesheets/controller_name.css.scss`
- `test/functional/controller_name_controller_test.rb`
- `test/unit/helpers/controller_name_helper_test.rb`

Then add routes manually to `config/routes.rb`.

### Adding a New Model

```bash
rails generate model ModelName field1:type field2:type
rake db:migrate
```

### Adding a New Route

Edit `config/routes.rb`. For RESTful resources:
```ruby
resources :model_name
```

For simple GET routes (current pattern):
```ruby
get "controller_name/action_name"
```

## Environment Differences

| Setting | Development | Test | Production |
|---------|-------------|------|------------|
| Cache classes | false (live reload) | true | true |
| Show errors locally | true | true | false |
| Asset compression | false | false | true |
| Asset debug mode | true | false | false |
| Static asset serving | Rails | Rails | Web server (nginx/Apache) |
| Log level | Debug | Stderr | Info |
| CSRF protection | enabled | disabled | enabled |

## Known Issues / Notes for AI Assistants

1. **Typo in route/action**: `uno_mas/conctatos` has a typo (`conctatos` instead of `contactos`). Preserve this unless explicitly asked to fix it, as changing it would require updating the controller, view file, route, and tests.

2. **Placeholder controllers**: Several controllers (`caballo`, `gallo`, `gato`, `perro`, `rata`) exist in `app/controllers/` and have corresponding helper/asset files and tests, but have no routes. These appear to be practice artifacts.

3. **Empty models/mailers**: The `app/models/` and `app/mailers/` directories only contain `.gitkeep` files. There are no ActiveRecord models or mailers currently in use.

4. **Rails 3.2.2 is outdated**: This is a legacy Rails version (circa 2012). Many APIs, generators, and conventions may differ from modern Rails (7.x+). Do not apply modern Rails patterns without verifying compatibility.

5. **No authentication**: There is no authentication or authorization system in place.

6. **All views are placeholders**: Current views are the default scaffold output ("Find me in app/views/..."). They need real content to be useful.
