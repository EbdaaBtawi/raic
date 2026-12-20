# 🤖 RAIC Website: Robotics & AI Club

**A multi-page Flask web app for the Robotics & AI Club (RAIC) at Umm Al-Qura University. It handles member registration, events, attendance points and badges, feedback, and web analytics.**

> Team project for the Web Analytics course, Department of Data Science, Umm Al-Qura University.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Google Analytics](https://img.shields.io/badge/Google_Analytics-E37400?logo=googleanalytics&logoColor=white)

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

### Web analytics
The site is connected to **Google Analytics (GA4)** with custom events. It also tracks its own usage and serves it as JSON at `/api/analytics`:
- Page views per page and average time on page
- Bounce rate, based on single-page sessions
- Goal conversions, such as completed registrations
- Average feedback rating
- Members grouped by interest and academic year

## Tech stack
- **Backend:** Flask, Flask-SQLAlchemy, MySQL (SQLite for local runs)
- **Admin:** Flask-Admin
- **Frontend:** Jinja2 templates, CSS and vanilla JavaScript, with fetch-based forms and analytics tracking
- **Analytics:** Google Analytics (GA4) and a custom analytics API
- **Hosting:** PythonAnywhere. The live site is offline now that the free hosting period has ended.

## My contribution
I developed the **backend**:
- Flask app and database models
- Member registration with validation
- Notifications
- Attendance points and badges
- **Google Analytics** integration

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
For local runs, the app uses SQLite. The database is created automatically and filled with sample events and achievements on first run.
