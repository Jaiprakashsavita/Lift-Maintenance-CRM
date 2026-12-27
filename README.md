# Lift Maintenance CRM

A lightweight PHP & MySQL CRM and field-service management application designed for elevator and lift maintenance companies to manage clients, lifts, projects, service jobs, field workers, live map tracking, automated reminders, and PDF reports.

## Key Features

- **Dashboard & Analytics:** Centralized overview of active jobs, lifts, clients, and maintenance schedules.
- **Client, Project & Lift Management:** Track clients, site locations, projects, and individual lift assets.
- **Job & Worker Dispatch:** Assign maintenance jobs to technicians and manage field worker schedules.
- **Live Map & Location Tracking:** Interactive Leaflet-based map view (`assets/vendor/leaflet`) for tracking locations and field activity.
- **Automated Reminders:** Built-in reminder system with cron job support (`cron/reminders.php`) and email notifications (`app/Core/Mailer.php`).
- **Reporting & PDF Export:** Generate operational reports and downloadable PDFs (`app/Services/ReportPdf.php`).
- **Role-Based Access & Authentication:** Session-based login, access control (`app/Services/Access.php`), and shareable links (`share.php`).

## Tech Stack

- **Backend:** PHP (MVC-style REST API in `api/` & `app/`)
- **Database:** MySQL / MariaDB (`database/database.sql`)
- **Frontend:** Vanilla JavaScript (modular SPA views in `assets/js/`), HTML, CSS (`assets/css/app.css`)
- **Mapping:** Leaflet.js
- **Server:** Apache (`.htaccess`)

## Project Structure

```text
lift-maintenance-crm/
├── api/                    # REST API entry point (index.php)
├── app/
│   ├── Controllers/        # Auth, Clients, Dashboard, Jobs, Lifts, Locations, Projects, Reminders, Reports, Settings, Workers
│   ├── Core/               # Database, Auth, Env, Mailer, Pdf, Request, Response, Session, Validator
│   └── Services/           # Access control, ReminderService, ReportService, ReportPdf
├── assets/
│   ├── css/                # Application styles
│   ├── img/                # Favicon and static images
│   ├── js/                 # Core frontend modules & view scripts
│   └── vendor/leaflet/     # Leaflet map library
├── config/
│   ├── .env.example        # Environment configuration template
│   └── config.sample.php   # PHP configuration template
├── cron/
│   └── reminders.php       # Scheduled reminder script
├── database/
│   └── database.sql        # Database schema
├── storage/
│   └── logs/               # Application log directory
├── app.php                 # Main authenticated application shell
├── index.php               # Root entry point
├── install.php             # Web-based installer
├── login.php               # Login page
└── share.php               # Public/shared view handler
```

## Getting Started

### Prerequisites

- PHP 8.0+ (with `pdo_mysql`, `mbstring`, and `openssl` extensions enabled)
- MySQL 5.7+ or MariaDB
- Apache Web Server with `mod_rewrite` enabled

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Configure Environment & Database**
   - Copy `config/.env.example` to `config/.env` (or `config/config.sample.php` to `config/config.php`) and fill in your database and SMTP mail credentials.
   - Create a new MySQL database and import `database/database.sql` (or run `install.php` in your browser to set up the application).

3. **Set Up Cron Job (Optional)**
   - Schedule `cron/reminders.php` to run periodically (e.g., daily or hourly) to trigger automated maintenance reminders:
     ```bash
     0 * * * * php /path/to/lift-maintenance-crm/cron/reminders.php
     ```

4. **Security Post-Install**
   - Delete or restrict access to `install.php` once installation is complete.
   - Ensure `storage/logs/` is writable by the web server.

## Security Notes

- Never commit `config/.env`, `config/config.php`, or real SMTP/database credentials to GitHub.
- Keep `storage/logs/` ignored via `.gitignore`.

## License

This project is proprietary. All rights reserved.
