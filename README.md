# CodeMentor - Collaborative Code Review Learning Platform

A Django platform for learning code review skills through AI feedback and community collaboration.

> **Status:** in development. User accounts work; code submission and AI reviews are not built yet.

## Contents

Features, Tech Stack, Setup, Pages, Everyday Commands, Project Structure, Architecture, Data Model, Application Code, Configuration, Learning Notes, Debugging Log, Known Issues, Roadmap

## Overview

CodeMentor is for developers who want to get better at reviewing code. The idea: submit a snippet, get an AI review from Claude, get feedback from other users, and earn points and badges as you improve.

## Features

**Working**

- Registration, login and logout
- Profile editing, including avatar upload
- Dashboard listing your 5 most recent code snippets
- Django admin for users, snippets, reviews, comments and badges

**Planned**

- Submit code snippets from the site
- AI code analysis using Claude
- Community peer reviews, comments and voting
- Gamification and skill tracking
- Learning paths based on your progress

## Tech Stack

- Python 3.12, Django 5.1.5
- PostgreSQL 16
- Redis 7 and Celery (configured, no tasks written yet)
- Docker and Docker Compose
- Bootstrap 5 and django-crispy-forms
- Anthropic Claude API (planned)

## Setup

### Prerequisites

- Docker with Docker Compose (on Kali: `sudo apt install docker-compose`)
- An Anthropic API key, only needed once AI reviews are built

### Installation

1. Clone the repository and move into it.

2. Copy the environment file:

   ```bash
   cp .env.example .env
   ```

3. Build and start the containers:

   ```bash
   sudo docker compose up --build -d
   ```

4. Create the database tables:

   ```bash
   sudo docker compose exec web python manage.py migrate
   ```

5. Create an admin account:

   ```bash
   sudo docker compose exec web python manage.py createsuperuser
   ```

6. Open http://localhost:8000

### Running the project

After the first-time installation, you only need this from the project folder:

```bash
sudo docker compose up -d                 # start all services
```

Then open http://localhost:8000 (admin: http://localhost:8000/admin).

```bash
sudo docker compose ps                    # check that services are running
sudo docker compose logs -f web           # follow the web logs (Ctrl+C to stop following)
sudo docker compose restart web           # restart Django
sudo docker compose down                  # stop everything, keeping the database
```

If you pulled changes that include new migrations or dependencies:

```bash
sudo docker compose up --build -d
sudo docker compose exec web python manage.py migrate
```

## Pages

| Address | Purpose | Login needed |
|---|---|---|
| `/` | Home | No |
| `/users/register/` | Create an account | No |
| `/users/login/` | Log in | No |
| `/users/logout/` | Log out (POST only) | No |
| `/users/profile/` | View and edit profile | Yes |
| `/users/dashboard/` | Recent snippets | Yes |
| `/admin/` | Django admin | Staff only |

## Everyday Commands

| Task | Command |
|---|---|
| Start | `sudo docker compose up -d` |
| Stop | `sudo docker compose down` |
| Rebuild after changing `requirements.txt` | `sudo docker compose up --build -d` |
| Recent logs | `sudo docker compose logs web --tail 20` |
| Django shell | `sudo docker compose exec web python manage.py shell` |
| Reset a password | `sudo docker compose exec web python manage.py changepassword <username>` |
| Make migrations after changing models | `sudo docker compose exec web python manage.py makemigrations` |

`docker compose down -v` also **deletes the database**.

## Project Structure

```
codementor/
├── codementor/          # Settings, main URLs, Celery setup
├── reviews/             # Snippet, review, vote and comment models
├── users/               # Profiles, badges, skills, auth views and forms
├── templates/           # HTML templates
│   └── users/
├── media/               # Uploaded files (created on first upload, not in Git)
├── docker-compose.yml   # db, redis, web and celery services
├── Dockerfile
├── manage.py
└── requirements.txt
```

## Architecture

```mermaid
flowchart LR
    B[Browser] --> W[web: Django]
    W --> D[(db: PostgreSQL)]
    W -. planned tasks .-> R[(redis)]
    R -.-> C[celery worker]
    C -.-> D
    C -. planned .-> A[Claude API]
```

| Service | Image | Port | Job |
|---|---|---|---|
| `web` | Built from `Dockerfile` | 8000 | Runs the Django development server |
| `db` | `postgres:16` | 5432 | Stores data in the `postgres_data` volume |
| `redis` | `redis:7-alpine` | 6379 | Message broker for Celery |
| `celery` | Built from `Dockerfile` | none | Background worker, for slow jobs such as AI reviews |

The project folder is mounted into `web` at `/app`, so code changes reload without a rebuild.

## Data Model

```mermaid
erDiagram
    User ||--|| UserProfile : has
    User ||--o{ UserBadge : earns
    Badge ||--o{ UserBadge : "awarded as"
    User ||--o{ SkillProgress : tracks
    User ||--o{ CodeSnippet : writes
    CodeSnippet ||--o{ Review : receives
    User |o--o{ Review : gives
    Review ||--o{ ReviewVote : gets
    User ||--o{ ReviewVote : casts
    CodeSnippet ||--o{ Comment : has
    User ||--o{ Comment : writes
    Comment |o--o{ Comment : "replies to"
```

`User` is Django's built-in model.

### `users` app

| Model | Main fields | Notes |
|---|---|---|
| `UserProfile` | bio, avatar, preferred_languages, reputation_points, level | `add_points()` levels up every 100 points |
| `Badge` | name, description, badge_type, icon, points_required | Bronze, silver, gold or platinum |
| `UserBadge` | user, badge, earned_at | One of each badge per user |
| `SkillProgress` | user, skill_area, level, experience_points | `add_experience()` levels up every 50 XP |

Two signals on `User` create a profile for each new account and save it whenever the user is saved.

### `reviews` app

| Model | Main fields | Notes |
|---|---|---|
| `CodeSnippet` | title, description, code, language, author, status, view_count | Status: pending, reviewed or archived. Newest first |
| `Review` | snippet, reviewer, reviewer_type, category, severity, content, helpfulness_score | `ai` or `community`. Reviewer may be empty for AI |
| `ReviewVote` | review, user, vote (+1 or -1) | One per user per review. Saving updates the review's score |
| `Comment` | snippet, author, content, parent | `parent` allows threaded replies |

## Application Code

### Views (`users/views.py`)

| View | What it does |
|---|---|
| `register` | Validates the form, creates the user, logs them in |
| `CustomLoginView` | Django's `LoginView` with a welcome message |
| `profile` | Edits account and profile details, shows badges and counts |
| `dashboard` | Loads 5 recent snippets, skill progress and badges (only snippets are displayed so far) |

Logout uses Django's `LogoutView`. `reviews/views.py` is still empty.

### Forms (`users/forms.py`)

| Form | Fields |
|---|---|
| `UserRegistrationForm` | username, email, first and last name, password twice |
| `UserUpdateForm` | username, email, first and last name |
| `UserProfileUpdateForm` | bio, avatar, preferred_languages |

### Templates

| File | Purpose |
|---|---|
| `base.html` | Navbar, messages, footer, Bootstrap |
| `home.html` | Landing page |
| `users/register.html`, `users/login.html` | Account forms |
| `users/profile.html` | Profile card, badges, edit form |
| `users/dashboard.html` | Recent snippets |

## Configuration

| Variable | Used for | Default |
|---|---|---|
| `SECRET_KEY` | Django signing | Insecure development value |
| `DEBUG` | `1` shows error pages | `0` (Compose sets `1`) |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT` | Database | Match `docker-compose.yml` |
| `REDIS_URL` | Celery broker and results | `redis://redis:6379/0` |
| `ANTHROPIC_API_KEY` | AI reviews (planned) | Empty |

Compose sets most of these itself; `ANTHROPIC_API_KEY` is read from `.env`. `settings.py` does **not** read `DATABASE_URL`, even though `.env.example` and Compose define it.

## Learning Notes

### How a request flows

`Browser → codementor/urls.py → app urls.py → view → template → response`

### Namespaced URLs

`users/urls.py` sets `app_name = 'users'`, and the main URL file must include it:

```python
path('users/', include('users.urls')),
```

Its URLs are then referred to with the prefix everywhere:

| Where | Example |
|---|---|
| Template | `{% url 'users:profile' %}` |
| View | `redirect('users:profile')` |
| Settings | `LOGIN_URL = 'users:login'` |

`home` has no prefix because it is defined in the main URL file.

### Logout needs POST

Django 5's `LogoutView` rejects GET with a 405, so logout is a form with `{% csrf_token %}`, not a link. GET is for fetching pages, POST is for changing things.

### Templates

- A child template only needs `{% extends %}` and its `{% block %}` tags. The HTML skeleton lives in `base.html`.
- `{{ ... }}` prints a value. `{% ... %}` runs a tag.
- `{% empty %}` handles a loop with nothing in it.
- A misspelt or missing field prints **nothing**, with no error.
- Filters change output: `{{ snippet.description|truncatewords:20 }}`.
- HTML collapses whitespace, so show code inside `<pre><code>`.

### Debugging

| Error | Usual meaning |
|---|---|
| `NoReverseMatch` | The URL name is wrong or missing its prefix |
| `TemplateDoesNotExist` | The template file is missing or misplaced |
| 405 Method Not Allowed | Right address, wrong request type |

On a Django error page, read **Exception Value** first, then find the traceback line in your own code (`/app/...`).

## Debugging Log

Every problem hit so far, in order.

| # | What happened | Cause | Fix |
|---|---|---|---|
| 1 | `unknown flag: --build`, `unknown command: docker compose` | Compose plugin not installed | `sudo apt install docker-compose` |
| 2 | `NoReverseMatch: 'users' is not a registered namespace` on `/` | `users.urls` never included in the main URLs | Added `path('users/', include('users.urls'))` and imported `include` |
| 3 | 405 when clicking Logout | A link sends GET, `LogoutView` needs POST | Replaced the link with a form |
| 4 | Logout form still did nothing | `action=""` posted to the current page, and an `<a>` inside the button still sent GET | Put the logout URL in `action` and removed the `<a>` |
| 5 | `Reverse for 'profile' not found` after saving profile (the data had saved) | `redirect('profile')` lacked the namespace | `redirect('users:profile')` |
| 6 | 405 after opening `/users/logout/` in the address bar | Typing an address sends GET | Not a bug: use the Logout button |
| 7 | Could not reproduce the logged-out error | Still logged in | Test in an Incognito window |
| 8 | `Reverse for 'login' not found` | `LOGIN_URL = 'login'` lacked the namespace | `LOGIN_URL = 'users:login'` |
| 9 | `TemplateDoesNotExist` on the dashboard | Template never created | Created `templates/users/dashboard.html` |
| 10 | Nothing shown when there were no snippets | Wrote `{{ empty }}` inside the loop | Used the `{% empty %}` tag |
| 11 | Dashboard text touched the left edge | No container around all the content | One `<div class="container mt-4">` wrapping everything |
| 12 | Title showed but no text under it | `snippet.content` is not a field, and templates fail silently | Used `snippet.description` |
| 13 | "Not authorized" in admin | Account was not staff | Logged in as a superuser, or set `is_staff` and `is_superuser` (local only) |
| 14 | Code displayed on one line | HTML collapses whitespace | Wrap code in `<pre><code>` |

### Forgotten login details

Passwords are stored as hashes, so they can be reset but not read:

```bash
sudo docker compose exec web python manage.py shell -c "from django.contrib.auth.models import User; print(list(User.objects.values_list('username', flat=True)))"
sudo docker compose exec web python manage.py changepassword <username>
```

## Known Issues

| Issue | Effect | Likely fix |
|---|---|---|
| "My Snippets" and "Submit Code" are placeholders | Links go nowhere | Build the snippet pages |
| No `snippet_detail` URL | "View on site" in admin fails | Add the detail view and URL |
| `static/` folder missing | Warning `staticfiles.W004` | Create the folder or remove `STATICFILES_DIRS` |
| `DATABASE_URL` is ignored | Changing it has no effect | Read it in settings, or remove it |
| Badge CSS classes don't match the template (`badge-bronze` vs `bg-bronze`) | Badges get no colour | Use `badge-{{ ... }}` in `profile.html` |
| Deleting a vote doesn't recalculate the score | `helpfulness_score` goes stale | Recalculate on delete |
| Nothing calls `add_points()` or `add_experience()` | Levels never change | Call them when reviews are built |
| `version:` line in `docker-compose.yml` | Harmless warning | Delete the line |
| `django-environ`, `python-dotenv`, `django-debug-toolbar` are not wired up | Unused dependencies | Configure or remove |
| No automated tests | Regressions go unnoticed | Add tests for auth and snippets |
| Development settings only | Unsafe to deploy | Turn off `DEBUG`, restrict `ALLOWED_HOSTS`, use real secrets |

## Roadmap

1. Code submission: form, view, URL, template
2. Snippet list and detail pages
3. AI reviews with Claude, run through Celery
4. Community reviews, comments and voting
5. Points, badges and skill progress
6. Tests and production settings