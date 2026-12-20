# 🤖 RAIC Website: Robotics & AI Club

**A multi-page Flask web app for the Robotics & AI Club (RAIC) at Umm Al-Qura University. It handles member registration, events, a points-and-badges leaderboard, feedback, and built-in site analytics.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![PythonAnywhere](https://img.shields.io/badge/Deployed_on-PythonAnywhere-1D9FD7)

## Features

| Page | What it does |
|---|---|
| **Home** | Club overview, upcoming events and the live member count |
| **Events** | Workshops, talks, competitions and meetings, with capacity and the points each one is worth |
| **Register** | Membership sign-up with validation. New members get 10 welcome points |
| **Leaderboard** | Top 20 members by points, with gamified badges: *Newcomer → Data Spark → Circuit Breaker → Bot Builder → AI Master* |
| **Achievements** | The club's wins, such as 1st place (Gold) at the MRC World Robotics Competition in Greece, 2026 |
| **Feedback** | A rating and comment form for members and visitors |
| **Admin panel** | Password-protected Flask-Admin dashboard to manage members, events, feedback and achievements |

### Built-in web analytics
The site tracks its own usage and serves it as JSON at `/api/analytics`:
- Page views per page and average time on page
- Bounce rate, based on single-page sessions
- Goal conversions, such as completed registrations
- Average feedback rating
- Members grouped by interest and academic year

## Tech stack
- **Backend:** Flask, Flask-SQLAlchemy, SQLite
- **Admin:** Flask-Admin
- **Frontend:** Jinja2 templates, CSS and vanilla JavaScript, with fetch-based forms and analytics tracking
- **Hosting:** PythonAnywhere

## Project structure
```
app.py              # models, routes, admin and analytics API
templates/          # base layout and one template per page
static/style.css    # styling
static/main.js      # form handling and page analytics
```

## Run locally
```bash
pip install Flask Flask-SQLAlchemy Flask-Admin Flask-Babel
python app.py
```
The SQLite database is created automatically and filled with sample events and achievements on first run.
