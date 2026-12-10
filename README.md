# SIS Website

A responsive Django website for the School of Interdisciplinary Studies at MSU-IIT, built as an OJT project. This is the original local version, running on MySQL.

## Features

- Shared `base.html` master template with reusable partials
- Fully responsive layout (custom properties, `clamp()`, flexbox, and Grid)
- Live search bar with word-start matching and department aliases
- Program, track, and subject pages backed by a normalized database
- Faculty & Staff pages

## Tech Stack

- Python 3.12+
- Django 6.0
- MySQL 8.x
- HTML, CSS

## Getting Started

### Prerequisites

- Python 3.12 or newer
- MySQL Server 8.x, running locally on port 3306
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
```

Make sure you are in the folder that contains `manage.py`.

### 2. Create and activate a virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` at the start of your terminal line.

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

<details>
<summary>If <code>mysqlclient</code> fails to install</summary>

- **Windows:** try `pip install mysqlclient --only-binary :all:`, or download a prebuilt wheel that matches your Python version.
- **macOS:** run `brew install mysql pkg-config`, then install the requirements again.
- **Linux (Debian/Ubuntu):** run `sudo apt install python3-dev default-libmysqlclient-dev build-essential pkg-config`, then install the requirements again.

</details>

### 4. Create the database

In MySQL (command line or MySQL Workbench), run:

```sql
CREATE DATABASE sisdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5. Set up your environment variables

Copy `.env.example` to `.env` (in the same folder as `manage.py`).

**Windows**

```bash
copy .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Then open `.env` and fill in your own values:

| Variable | Description |
| --- | --- |
| `SECRET_KEY` | Any long random string |
| `DEBUG` | `True` for local development |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` |
| `DB_NAME` | `sisdb` |
| `DB_USER` | Your MySQL username |
| `DB_PASSWORD` | Your MySQL password |
| `DB_HOST` | `127.0.0.1` |
| `DB_PORT` | `3306` |

To generate a `SECRET_KEY`:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

> **Important:** never commit `.env` to Git. It is already listed in `.gitignore`.

### 6. Run migrations

```bash
python manage.py migrate
```

### 7. (Optional) Create an admin account

```bash
python manage.py createsuperuser
```

The admin panel is at http://127.0.0.1:8000/admin/

### 8. Run the server

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

## About the Data

The database is empty after running migrations, so pages like programs, subjects, and Faculty & Staff will show no content until data is added. You can either:

- Add records through the admin panel, or
- Import a database dump from the project owner:

  ```bash
  mysql -u YOUR_USER -p sisdb < dump.sql
  ```

  Run this after creating the database in step 4. Skip step 6 if the dump already includes the tables.

Uploaded media files (the `/media/` folder) are not stored in Git. Ask the project owner for a copy and place it next to `manage.py`.

## Troubleshooting

| Error | Likely cause |
| --- | --- |
| `Access denied for user` | `DB_USER` or `DB_PASSWORD` in `.env` doesn't match your MySQL login |
| `Can't connect to MySQL server` | MySQL isn't running, or `DB_HOST` / `DB_PORT` is wrong |
| `Unknown database 'sisdb'` | Step 4 was skipped, or `DB_NAME` in `.env` doesn't match |
| `SECRET_KEY setting must not be empty` | `.env` is missing, in the wrong folder, or `SECRET_KEY` is blank |
| `ModuleNotFoundError` | The virtual environment isn't activated, or step 3 was skipped |

Every time you open a new terminal to work on the project, activate the virtual environment (step 2) before running the server.
