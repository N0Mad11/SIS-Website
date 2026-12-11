# SIS Website

## Description

A responsive Django website for the School of Interdisciplinary Studies at MSU-IIT, built as an OJT project. It uses a shared `base.html` master template, a live search bar with department aliases, and a normalized MySQL database for programs, tracks, and subjects. This is the original local version, before the Vercel deployment.

Deployed version through Vercel: https://sis-website-nine.vercel.app

## Requirements

- Python 3.12 or newer
- MySQL Server 8.x, running locally on port 3306
- Git
- Python packages listed in `requirements.txt` (Django 6.0.2, mysqlclient, python-dotenv, Pillow)

## How to Set Up

### Setting up Django

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
```

Make sure you are in the folder that contains `manage.py`.

**2. Create and activate a virtual environment**

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

If `mysqlclient` fails to install:

- **Windows:** try `pip install mysqlclient --only-binary :all:`
- **macOS:** run `brew install mysql pkg-config`, then install again
- **Linux (Debian/Ubuntu):** run `sudo apt install python3-dev default-libmysqlclient-dev build-essential pkg-config`, then install again

**4. Create your `.env` file**

Copy `.env.example` to `.env` in the same folder as `manage.py`.

Windows:

```bash
copy .env.example .env
```

macOS / Linux:

```bash
cp .env.example .env
```

Open `.env` and fill in your own values:

| Variable | Description |
| --- | --- |
| `SECRET_KEY` | Any long random string |
| `DEBUG` | `True` for local development |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` |
| `DB_NAME` | Any database name you choose (must match the one you create in MySQL) |
| `DB_USER` | Your MySQL username |
| `DB_PASSWORD` | Your MySQL password |
| `DB_HOST` | `127.0.0.1` |
| `DB_PORT` | `3306` |

To generate a `SECRET_KEY`:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

> Never commit `.env` to Git. It is already listed in `.gitignore`.

Next, set up MySQL below before running the project.

### Setting up MySQL

**1. Install and start MySQL Server**

Download MySQL Community Server 8.x from https://dev.mysql.com/downloads/mysql/ and make sure the server is running on port 3306.

**2. Create the database**

Open MySQL (command line or MySQL Workbench) and run:

```sql
CREATE DATABASE your_database_name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Use any name you like, but it must match `DB_NAME` in your `.env`.

**3. Check your credentials**

Make sure `DB_USER` and `DB_PASSWORD` in `.env` match a MySQL account that can access your database.

**4. Create the tables**

With your virtual environment activated:

```bash
python manage.py migrate
```

**5. (Optional) Import existing data**

The database is empty after migrating, so pages like programs, subjects, and Faculty & Staff will show no content. Either add records through the admin panel (`python manage.py createsuperuser`, then visit http://127.0.0.1:8000/admin/), or import a dump from the project owner:

```bash
mysql -u YOUR_USER -p your_database_name < dump.sql
```

Uploaded media files (the `/media/` folder) are not stored in Git. Ask the project owner for a copy and place it next to `manage.py`.

**6. Run the server**

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.
