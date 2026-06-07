# TalentBridge — Smart Hiring Platform

Full-stack job portal with AI resume ranking, built with Flask + SQLite.

## Setup & Run

```bash
# 1. Install dependencies
pip install flask werkzeug pdfminer.six python-docx

# 2. Run the app
python app.py

# 3. Open browser
http://localhost:5000
```

## Demo accounts

| Role      | Email               | Password |
|-----------|---------------------|----------|
| Candidate | arjun@demo.com      | demo123  |
| Candidate | priya@demo.com      | demo123  |
| Company   | google@demo.com     | demo123  |
| Company   | zomato@demo.com     | demo123  |
| Company   | infosys@demo.com    | demo123  |

## Features

### Part 1 — Auth & Structure
- MySQL-compatible SQLite schema (candidates, companies, jobs, applications, saved_jobs)
- Candidate registration / login / logout
- Company registration / login / logout
- Bcrypt-style password hashing via werkzeug

### Part 2 — Job Module
- Companies post jobs (title, dept, type, mode, skills, salary, deadline)
- Job listing with search, filter by type/dept, sort, pagination
- Job detail page with full description & requirements
- One-click apply with cover letter, salary, notice period

### Part 3 — Resume Upload & Parsing
- Upload PDF / DOC / DOCX / TXT (up to 10 MB)
- Auto-extracts text via pdfminer.six / python-docx
- Parses 50+ skill keywords from resume text
- Merges extracted skills with candidate profile

### Part 4 — AI Resume Ranking
- Scores every applicant against job requirements
- Breakdown: Skills 40% · Experience 25% · Education 15% · Profile 20%
- Shows matched vs missing skills per candidate
- One-click shortlist / interview / reject from ranking view

### Part 5 — Dashboards
- **Candidate**: application tracker, saved jobs, AI-recommended jobs, skills view, profile completeness meter
- **Company**: stats overview, 6-stage Kanban pipeline, job postings manager, AI ranking per job, company profile settings

## Project Structure
```
talentbridge/
├── app.py                  # All routes, DB helpers, AI engine
├── talentbridge.db         # SQLite database (auto-created)
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── jobs.html
│   ├── job_detail.html
│   ├── apply_job.html
│   ├── companies.html
│   ├── candidate_register.html
│   ├── candidate_login.html
│   ├── candidate_dashboard.html
│   ├── candidate_profile.html
│   ├── upload_resume.html
│   ├── company_register.html
│   ├── company_login.html
│   ├── company_dashboard.html
│   ├── company_profile.html
│   ├── post_job.html
│   ├── job_applicants.html
│   └── ai_ranking.html
└── static/
    └── uploads/            # Resume files stored here
```
