# Development

## Getting Started

First, install requirements and initialize the database following [INSTALL.md](https://github.com/AppraiseDev/OCELoT/blob/master/INSTALL.md), and start the server.

Then, create first test sets and submissions:
1. Login to the admin panel (http://127.0.0.1:8000/admin) with your superuser account.
2. Add two new languages.
3. Add a new test set. For example, WMT test sets in SGML and TXT format can be used.
4. Logout and "Register your team". Save the token number.
5. Logged in as a team "Create submission". If none test set is available, check the campaign deadline currenlty hardcoded in `leaderboard/views.py`.
6. Submissions should be visible on the home page.

## Directory Structure

    .
    ├── leaderboard  # Implements competitions, test sets, submissions, etc.
    ├── ocelot       # Main Django App files
    ├── submissions  # Storage for submitted files, automatically created
    └── testsets     # Storage for test sets, automatically created

## Database

Generating the database diagram. On Ubuntu 20.04, install packages:

    sudo apt-get install graphviz-dev graphviz pkg-config python3-pygraphviz
    pip install django-extensions pygraphviz graphviz

Add `django_extensions` to `INSTALLED_APPS` in `ocelot/settings.py`, then run:

    python manage.py graph_models -a -g -o db.png

The diagram generated for v0.0.1: [[images/db.png]]

## Python Code Validation

Code format/type checks are run automatically for new code. You may test them locally via:

    pip install black mypy pylint-fail-under reorder-python-imports safety  # Install requirements
    black -S -l 75 --check .
    find . -name "*.py" | xargs mypy
    find . -name "*.py" | xargs pylint-fail-under --fail_under 9
    find . -name "*.py" | xargs reorder-python-imports --diff-only

Notes:
- All migration files will start with `# pylint: disable=invalid-name,missing-docstring`

## Testing

Unit tests:

    python manage.py test