# 📘 SmartStudy AI

**Student Productivity & Learning System** — a lightweight web app that helps students plan their study time, track subjects and tasks, spot their weak areas, and get AI-powered study advice.

Built as a simple, self-contained project: no heavy frameworks, no paid infrastructure required — just Python, Flask, and MySQL (via XAMPP).

---

## ✨ Features

- 🔐 **Student Login / Signup** — secure password hashing (Werkzeug)
- 👑 **Admin Panel** — the first person to sign up automatically becomes admin and can view every user's data, promote/demote other admins, and remove accounts
- 📊 **Personal Study Dashboard** — progress %, today's plan, today's tasks, weak subjects, at a glance
- 📅 **Daily Study Planner** — schedule study slots per date/time
- 📚 **Subjects Management** — add subjects with a self-rated confidence level
- 📝 **Notes / Learning Material** — save notes, optionally linked to a subject
- ✅ **Tasks & Goals Tracking** — due dates, subject linking, mark done/goal
- 📈 **Progress Analytics** — subject-wise completion table + overall progress bar
- ⚠️ **Weak Subject Detection** — automatic scoring based on task completion + confidence
- 🤖 **AI Study Assistant** — powered by the Grok (xAI) API, with a built-in fallback so it always works, even without a key
- 💬 **Motivational Quotes** — built-in quote list on the dashboard, no external API needed

> Google Calendar and OpenWeather integration are left as optional future additions (see [Roadmap](#-roadmap)).

---

## 🧱 Tech Stack

| Layer      | Technology                                  |
|------------|----------------------------------------------|
| Frontend   | HTML, CSS, JavaScript (Jinja2 templates)     |
| Backend    | Python, Flask                                |
| Database   | MySQL (via XAMPP), Flask-SQLAlchemy ORM      |
| AI         | Grok (xAI) API — OpenAI-compatible SDK (optional, with local fallback) |
| Auth       | Flask sessions + Werkzeug password hashing   |

---

## 📂 Project Structure

```
smartstudy/
├── app.py                # Flask app: config, models, routes, business logic
├── requirements.txt      # Python dependencies
├── templates/            # Jinja2 HTML pages
│   ├── base.html
│   ├── login.html
│   ├── signup.html
│   ├── dashboard.html
│   ├── subjects.html
│   ├── notes.html
│   ├── tasks.html
│   ├── planner.html
│   ├── analytics.html
│   ├── ai_assistant.html
│   ├── admin.html
│   └── admin_user_detail.html
└── static/
    ├── style.css
    └── script.js
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- [XAMPP](https://www.apachefriends.org/) (for MySQL + phpMyAdmin)
- A Grok (xAI) API key *(optional — the app works without one)*

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/smartstudy-ai.git
cd smartstudy-ai/smartstudy
```

### 2. Start XAMPP and create the database

1. Open the XAMPP Control Panel and start **Apache** and **MySQL**.
2. Go to `http://localhost/phpmyadmin`.
3. Click **New** → name the database **`smartstudy`** → **Create**.

Tables are created automatically the first time the app runs — no manual SQL needed.

### 3. Install dependencies

```bash
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 4. Configure the app

Open `app.py` — the `CONFIG` section at the top is the only place you need to edit:

```python
GROK_API_KEY = "PASTE-YOUR-GROK-API-KEY-HERE"
GROK_BASE_URL = "https://api.x.ai/v1"
GROK_MODEL = "grok-4-fast"

MYSQL_HOST = "localhost"
MYSQL_PORT = 3306
MYSQL_USER = "root"
MYSQL_PASSWORD = ""            # XAMPP default is empty
MYSQL_DATABASE = "smartstudy"
```

- Paste a real Grok API key (from [console.x.ai](https://console.x.ai)) to enable AI-generated answers, or leave the placeholder to use the built-in fallback assistant.
- Default MySQL values match a standard XAMPP install — only change them if your setup differs.
- **First-time setup / upgrading from an older copy:** if you already had a `smartstudy` database from before the Admin Panel was added, drop the `user` table (or the whole database) in phpMyAdmin and let the app recreate it — SQLAlchemy's `create_all()` only creates missing tables, it won't add the new `is_admin` column to an existing table.

### 5. Run the app

```bash
python3 app.py
```

Open **http://localhost:5000** in your browser and sign up for a new account.

---

## 🧠 How It Works

**Architecture**

```
Browser (HTML/CSS/JS)  ⇄  Flask (app.py)  ⇄  MySQL (XAMPP)
```

- Every page (`Dashboard`, `Notes`, `Tasks`, etc.) is a Jinja2 template in `templates/`, rendered by a Flask route with the relevant data.
- `static/style.css` and `static/script.js` handle styling and small client-side behavior (like auto-dismissing flash messages).

**Authentication**

Signup hashes the password with `werkzeug.security` before storing it — plaintext passwords are never saved. Login checks the hash and stores `user_id` in the session; every protected route checks that session before rendering.

**Core data model**

`Subject`, `Note`, `Task`, and `StudyPlan` are SQLAlchemy models mapped directly to MySQL tables. All create/update/delete actions go through standard Flask routes and forms — no manual SQL required.

**Weak Subject Detection**

Each subject gets a score from 0–100:

```
score = (task completion rate × 60%) + (self-rated confidence × 20 × 40%)
```

Subjects with the lowest scores are flagged as "weak" and surfaced on the Dashboard and Analytics page.

**AI Study Assistant**

If a real `GROK_API_KEY` is set, the assistant sends your question plus your current weak-subject context to Grok for a personalized answer. If no key is set, it falls back to built-in rule-based advice — the feature never crashes or blocks the rest of the app.

---

## 👑 Admin Panel

The app has a built-in `/admin` section — no need to open phpMyAdmin to see what your users are doing.

**How someone becomes admin**

The very first person to sign up on a fresh, empty database is automatically made an admin. Everyone who signs up after that is a regular user. If you need to promote or demote someone later, an existing admin can do it from the Admin Panel itself with one click — no database editing required.

**What the Admin Panel shows**

- A list of every registered user, when they joined, and their role
- Total counts of subjects, tasks, notes, and planner slots across the whole app
- A per-user detail page showing exactly what that student has added (subjects, tasks, notes, planner slots)
- Buttons to promote/demote a user to admin, or delete a user's account entirely

**Local development vs. after deployment**

While you're developing locally, `MYSQL_HOST=localhost` points at your own XAMPP MySQL — that's why you need MySQL running in the XAMPP Control Panel to see anything. Once you deploy the app and switch to a cloud database (see [Roadmap](#-roadmap) or your hosting provider's MySQL add-on), the app talks to that cloud database instead, and it stays online 24/7 on its own — XAMPP is no longer involved at all.

To check what users are adding on the live/deployed site, just open your deployed site's URL, go to `/admin`, and log in with your own account (the one that was first to sign up). That's it — no phpMyAdmin, no starting XAMPP, from any browser, any device. phpMyAdmin (or the equivalent tool your cloud database provider gives you) is only needed if you want to look at raw SQL tables directly, which most people don't need to do day-to-day.

**Note:** local test data created in XAMPP does **not** automatically appear in your deployed database — they are two separate databases. If you want your local test data to show up after deployment, export the `smartstudy` database from phpMyAdmin and import it into your cloud database.

---

## 🐛 Troubleshooting

| Problem | Fix |
|---|---|
| `Can't connect to MySQL` | Make sure MySQL is running in the XAMPP Control Panel |
| `Unknown database 'smartstudy'` | Create the database in phpMyAdmin (see Step 2) |
| `No module named 'pymysql'` | Re-run `pip install -r requirements.txt` |
| `Unknown column 'user.is_admin'` | Your database was created before the Admin Panel was added. Drop the `user` table (or the whole `smartstudy` database) in phpMyAdmin, then rerun the app so it recreates the tables with the new column. |

---

## 🗺️ Roadmap

- [ ] Google Calendar API integration (sync the planner)
- [ ] OpenWeather API (study-environment suggestions)
- [ ] Chart.js visual analytics
- [ ] Email/notification reminders for due tasks

---

## 🤝 Contributing

Contributions are welcome. Fork the repo, create a feature branch, and open a pull request.

## 📄 License

This project is open source and available for personal or educational use.
