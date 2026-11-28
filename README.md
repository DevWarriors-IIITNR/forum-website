# IIIT-NR Campus Forum

A discussion forum for IIIT Naya Raipur: posts, comments, keyword search, Google sign-in, and moderation. Built with Django, HTMX, and Bootstrap 5.

## Features

- **Google OAuth only** through django-allauth; profiles are created on first sign-in.
- **Posts and comments** with author attribution.
- **HTMX in-page updates** for posting, commenting, deleting, and live search (500 ms debounce) without full page reloads.
- **Moderation:** soft-deleted posts and comments, ban enforcement, and delete permission for the author or staff.
- **Keyword search** over post titles and bodies.
- **Responsive Bootstrap 5 UI** with a light/dark color scheme.

## How it works

```mermaid
flowchart LR
  B[Browser<br/>Bootstrap + HTMX] --> V[Django views]
  V --> DB[(PostgreSQL)]
  V --> P[HTMX partials]
  B --> A[django-allauth]
  A --> G[Google OAuth]
```

Views return full pages on normal navigation and partial templates from `templates/partials/` for HTMX swaps. Search and comment creation are HTMX POST requests that target the post or comment list.

## Data model

| Model | Fields |
|---|---|
| `Profile` | `user`, `picture`, `is_banned` |
| `Post` | `title`, `body`, `user`, `is_deleted`, `created_at` |
| `Comment` | `body`, `post`, `user`, `is_deleted`, `created_at` |

## Tech stack

`Django 5` `PostgreSQL` `django-allauth` `HTMX` `Bootstrap 5`

## My role

Built the forum end to end: Django models and views, the PostgreSQL schema, Google OAuth through allauth, moderation and ban handling, HTMX partials, and the Bootstrap interface.

## Getting started

Prerequisites: Python 3.13, PostgreSQL, and pipenv.

```sh
git clone https://github.com/DevWarriors-IIITNR/forum-website.git
cd forum-website
pipenv install
pipenv shell

export POSTGRESQL_PASSWORD=your-postgres-password
export DJANGO_SECRET_KEY=generate-a-new-key
export DJANGO_DEBUG=1

createdb iiitnr_forum
python manage.py migrate
python manage.py runserver
```

Create a Google OAuth client and add it as a Social Application in the Django admin (the provider is configured as `google` with profile/email scopes).

## Security notes

- This is a **prototype**, deployed temporarily for testing. Do not host it as-is.
- `SECRET_KEY` and `DEBUG` are read from `DJANGO_SECRET_KEY` and `DJANGO_DEBUG`, with development-only defaults. A development key was previously committed and has been removed from the repository history; if the app was ever deployed with it, treat it as compromised and rotate it.
- `POSTGRESQL_PASSWORD` is already read from the environment.

## License

MIT — see [LICENSE](LICENSE).
