# CareerBridge

A recruitment and career-grooming platform that connects job candidates with companies through company-authored skill assessments. A candidate's profile reaches the employer only after they pass that employer's assessment. Candidates who fail are sent to grooming material before one retake.

## Core Flow

1. A company posts a job and builds an MCQ assessment for it.
2. A candidate applies and takes the assessment (attempt 1).
3. **Pass:** the candidate's profile is forwarded to the company.
4. **Fail:** the candidate is sent to grooming resources for that role.
5. After finishing grooming and waiting out the cooldown, the candidate takes attempt 2.
6. **Pass on attempt 2:** the profile is forwarded. **Fail:** the application closes.

## Features

### Candidate portal
- Signup, login and dashboard
- Profile with skills, education, experience and CV upload, each section editable on its own
- Job browsing and applying
- Timed assessment with server-side timer and progressive autosave
- Result page and role-based grooming page
- Application tracker with the next step for each application

### Company portal
- Signup, login and dashboard
- Company profile with logo, shown to candidates
- Job posting and editing, saved section by section
- Quiz builder for each job's assessment
- Applicant list and individual applicant view (only candidates who passed)

### Shared
- Community feed: a single post can include text, image, video and file, with likes and comments
- Notifications with an unread badge for exam results, new applications, job matches and post activity

## Business Rules

- A candidate cannot apply if there isn't enough time left before the job deadline for a second attempt.
- Assessment questions lock (`assessments.locked_at`) once any candidate submits attempt 1.
- The timer runs on the server from `expires_at`, so closing the tab doesn't stop it. Answers are saved to `attempt_answers` as the candidate goes.
- Attempt 2 unlocks only after grooming is completed (tracked in `grooming_progress`).
- Each candidate can apply to a job only once (`UNIQUE (job_id, candidate_id)`), and each application has at most one attempt per attempt number (`UNIQUE (application_id, attempt_no)`).
- Grooming is set per job through `grooming_type`:
  - `suggested`: matches the job title to a role through `grooming_role_aliases` / `grooming_roles`
  - `custom`: uses the company's own `grooming_url`
  - `none`: no grooming

## Tech Stack

- **Backend:** PHP (PDO, prepared statements, `password_hash` / `password_verify`)
- **Database:** MySQL / MariaDB
- **Frontend:** HTML, plain CSS, vanilla JS
- **Local environment:** XAMPP (Apache + MySQL)

## Project Structure

careerbridge/
├── html/        Static pages (landing, how it works)
├── css/         landingpage.css, auth.css, dashboard.css
├── js/          Client scripts (e.g. quiz.js)
├── php/         Auth, portals, assessment, grooming, feed, notifications
├── uploads/     Logos, CVs, post media
└── sql/         Schema files

## Setup

1. Install XAMPP and start Apache and MySQL.
2. Copy the `careerbridge/` folder into `C:\xampp\htdocs\`.
3. In phpMyAdmin, create a database and import the schema files in order, starting with `database.sql` and then `database-part2.sql` and any later parts.
4. Set the database credentials in the config file.
5. Open `http://localhost/careerbridge/html/landingpage.html`.

Always open the site through Apache (`http://localhost/...`). Opening it with `file:///` or Live Server will not run the PHP.

## Authentication

There is one `users` table with a `role` enum (`candidate` / `company`), plus a separate profile table for each role. Sessions keep a separate login for each portal (`$_SESSION['logins']['candidate']` and `$_SESSION['logins']['company']`), so both portals can be open in the same browser without one replacing the other.

## Design

- Font: Poppins
- Colors: blue `#2563eb`, navy `#0f1c33`
- Plain CSS, no animations

## Demo Data

The seed data includes nine candidates and two companies (BrightLeaf Technologies and DataNest Analytics) with four jobs. Each job has a 10-question quiz, and the applications cover every pipeline branch: pass on the first try, fail then pass, fail both attempts, and applied but not started.
