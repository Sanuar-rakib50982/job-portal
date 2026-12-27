# CareerBridge Job Portal

A multi-role web-based recruitment system built with PHP, MySQL and the MVC pattern. Job seekers find and apply for jobs, employers and recruiters post jobs and manage applicants, and an admin runs the whole platform.

Group project for the Web Technologies course at American International University-Bangladesh (AIUB). **I was the group leader and built the Admin module.**

![Admin dashboard](screenshots/admin-dashboard.png)

## Roles
| Role | What they can do |
|---|---|
| **Admin** | Manage users, categories, jobs, complaints, policies, announcements and analytics |
| Job seeker | Build a profile, upload a resume, search, save and apply for jobs, set job alerts, message employers |
| Employer | Post jobs, review applications, update candidate status, message applicants |
| Recruiter | Post jobs for client companies, contact job seekers, manage applications |

## My part: the Admin module
- **Dashboard:** live totals for users, jobs, applications, pending verifications and open complaints
- **User management:** search and filter users, approve employers and recruiters, suspend and reactivate accounts
- **Category management:** add, edit and delete job categories, with deletion blocked while active jobs use them
- **Job management:** filter all jobs, close or reactivate them with a reason, and mark jobs as featured with AJAX
- **Complaint handling:** review, resolve with an admin note, or reopen complaints
- **Policies and announcements:** set platform limits and publish notices to all users
- **Analytics and CSV export:** jobs by category, applications over time, top employers and a downloadable monthly report
- **Role-based access:** PHP sessions stop non-admin users from opening admin pages
- **Admin action log:** approvals, suspensions and complaint decisions are recorded
- I also polished the landing, login and registration pages and added 11-digit phone number validation.

All database queries use prepared statements to protect against SQL injection.

## Screenshots
| User management | Job management |
|---|---|
| ![User management](screenshots/user-management.png) | ![Job management](screenshots/job-management.png) |

| Complaints | Analytics |
|---|---|
| ![Complaints](screenshots/complaints.png) | ![Analytics](screenshots/analytics.png) |

| Categories | Access denied for non-admins |
|---|---|
| ![Categories](screenshots/category-management.png) | ![Access denied](screenshots/access-denied.png) |

## Architecture
![MVC architecture](screenshots/architecture.png)

```
app/
  config/       database connection
  controllers/  AdminController, SeekerController, EmployerController, RecruiterController
  models/       User model
  views/        pages for each role
  helpers/      login and role checks
api/            AJAX endpoints that return JSON
database/       schema.sql and migrations
public/         CSS, JavaScript and uploads
```

## Tools
PHP, MySQL, HTML, CSS, JavaScript, AJAX/JSON, MVC, XAMPP, Git and GitHub (feature branches and pull requests)

## How to run
1. Install [XAMPP](https://www.apachefriends.org) and start **Apache** and **MySQL**.
2. Copy this project into `xampp/htdocs/job-portal`.
3. Open phpMyAdmin at `http://localhost/phpmyadmin`, create a database named `job_portal`, then import `database/schema.sql` followed by `database/migrations/001_admin_features.sql`.
4. If your MySQL login isn't the XAMPP default (`root` with no password), change it in `app/config/database.php`.
5. Open `http://localhost/job-portal` and register an account.
6. To make an admin, open the `users` table in phpMyAdmin and set that account's `role` to `admin` and `is_verified` to `1`.

## Report
The full project report for the Admin module, with code explanations, is in [`docs/CareerBridge_Admin_Module_Report.pdf`](docs/CareerBridge_Admin_Module_Report.pdf).

## Future improvements
Email verification and password reset, charts for analytics, real-time notifications, online deployment with HTTPS, and job recommendations that match seeker skills to job requirements.

## Team
Built by four students, each leading one role. Contributors: [@Sanuar-rakib50982](https://github.com/Sanuar-rakib50982), [@efat-khalid](https://github.com/efat-khalid), [@kamrul017799](https://github.com/kamrul017799), [@safin-55](https://github.com/safin-55)
