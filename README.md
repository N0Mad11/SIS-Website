# SIS Website

A responsive Django website for the School of Interdisciplinary Studies at MSU-IIT, built during On-the-Job Training. This is the original local version(6-6-26), running on MySQL.

Deployed version through Vercel: https://sis-website-nine.vercel.app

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
