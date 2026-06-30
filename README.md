# FeedingHope 🍲❤️

FeedingHope is a PHP-based charity management platform that connects donors, volunteers, and staff to coordinate food donations, fundraising campaigns, child adoption applications, and community outreach programs.

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the Project](#running-the-project)
- [Default Roles](#default-roles)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

## About

FeedingHope is a full-stack web application built to support NGOs and charitable organizations in managing their day-to-day operations — from accepting food and monetary donations to handling adoption requests and keeping donors/members informed through blogs, galleries, and events.

## Features

- **Food Donor Management** — register and track food donors and their contributions
- **Fundraising** — create fundraisers, collect funds, and generate collection receipts
- **Donor Accounts** — donor sign-up, login, profile, and password management
- **Adopt-a-Child** — submit and review child adoption applications
- **Member Management** — manage members, member types, and staff accounts
- **Appointments** — schedule and view appointments
- **Content Management** — blog posts, photo albums/galleries, and event pages
- **Email Notifications** — powered by PHPMailer for transactional emails
- **Admin Dashboard** — central dashboard for staff to manage the platform

## Tech Stack

| Layer            | Technology              |
|-------------------|--------------------------|
| Language          | PHP                      |
| Database          | MySQL                    |
| Dependency Manager| Composer                 |
| Email             | PHPMailer (^6.8)         |
| Frontend          | HTML, CSS, JavaScript    |

## Project Structure

```
FeedingHope/
├── about.php                      # About us page
├── adoptachild.php                # Adopt-a-child listing
├── adoptachildapply.php           # Adoption application form
├── album.php                      # Photo album listing
├── appointment.php                # Appointment booking
├── blog.php                       # Blog listing
├── common.class.php               # Shared/common utility class
├── composer.json                  # Composer dependencies
├── composer.lock                  # Composer lock file
├── contact.php                    # Contact us page
├── dashboard.php                  # Admin/staff dashboard
├── databaseconnection.php         # Database connection config
├── displaymemberdetailed.php      # Detailed member view
├── displaymembers.php             # Member listing
├── displayphotos.php              # Photo listing
├── donor.php                      # Donor listing
├── donoraccount.php               # Donor account page
├── donorchangepassword.php        # Donor password change
├── donorprofile.php               # Donor profile page
├── fooddonor.php                  # Food donor management
├── footer.php                     # Site footer (shared layout)
├── fund.php                       # Fund listing
├── fundcollection.php             # Fund collection
├── fundcollectionreceipt.php      # Fund collection receipt
├── fundraiser.php                 # Fundraiser listing
├── funraiserdetailed.php          # Fundraiser detail page
├── gallery.php                    # Gallery page
├── header.php                     # Site header (shared layout)
├── index.php                      # Homepage
├── logout.php                     # Logout handler
├── member.php                     # Member management
├── membertype.php                 # Member type management
├── photo.php                      # Photo management
├── phpmailer.php                  # Email sending logic
├── single-blog.php                # Single blog post view
├── single-cause.php                # Single cause/campaign view
├── single-event.php               # Single event view
├── staff.php                      # Staff management
├── staffchangepassword.php        # Staff password change
├── staffprofile.php               # Staff profile page
├── viewadoptchildapply.php        # View adoption applications
├── viewalbum.php                  # View album
├── viewappointment.php            # View appointments
├── viewdonor.php                  # View donor records
├── viewfooddonor.php              # View food donor records
├── viewfund.php                   # View fund records
├── viewfundcollection.php         # View fund collection records
├── viewmember.php                 # View member records
├── viewmembertype.php             # View member type records
├── viewphoto.php                  # View photo records
└── viewstaff.php                  # View staff records
```

## Architecture

FeedingHope follows a **traditional server-rendered PHP architecture**:

```
┌─────────────┐      ┌──────────────────┐      ┌──────────────┐
│   Browser   │ <--> │  PHP Application  │ <--> │  MySQL DB    │
│  (HTML/CSS/ │      │  (index.php, etc) │      │ (donors,     │
│   JS, forms)│      │                   │      │  funds, etc.)│
└─────────────┘      └──────────────────┘      └──────────────┘
                              │
                              ▼
                      ┌──────────────────┐
                      │   PHPMailer       │
                      │ (email/notify)    │
                      └──────────────────┘
```

- **Presentation layer**: PHP files render HTML directly (e.g. `index.php`, `about.php`, `blog.php`)
- **Shared layout**: `header.php` and `footer.php` are included across pages for a consistent layout
- **Data layer**: `databaseconnection.php` handles the MySQL connection used by all modules
- **Business logic**: each module (donor, fund, member, staff, adoption) has its own management page (`*.php`) and a corresponding view page (`view*.php`)
- **Utilities**: `common.class.php` holds shared helper functions/classes
- **Notifications**: `phpmailer.php` wraps PHPMailer to send emails (e.g. confirmations, receipts)

## Prerequisites

Before you begin, make sure you have the following installed:

- PHP 7.4+ (or 8.x)
- MySQL or MariaDB
- Composer
- A local server stack such as **XAMPP**, **WAMP**, **MAMP**, or PHP's built-in server

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/FeedingHope.git
   cd FeedingHope
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Create the database**
   - Open phpMyAdmin (or your MySQL client)
   - Create a new database, e.g. `feedinghope`
   - Import the project's SQL file if available, or create the required tables (donors, members, funds, staff, food_donors, adoptions, etc.) matching the fields used in the `.php` files

4. **Configure the database connection**
   - Open `databaseconnection.php`
   - Update the credentials to match your local setup:
     ```php
     $host = "localhost";
     $username = "root";
     $password = "";
     $database = "feedinghope";
     ```

5. **Configure email (optional)**
   - Open `phpmailer.php`
   - Set your SMTP host, username, password, and port for sending emails

## Running the Project

### Option 1: Using XAMPP/WAMP/MAMP
1. Place the project folder inside `htdocs` (XAMPP) or `www` (WAMP)
2. Start Apache and MySQL from the control panel
3. Open your browser and go to:
   ```
   http://localhost/FeedingHope/index.php
   ```

### Option 2: Using PHP's built-in server
```bash
php -S localhost:8000
```
Then visit:
```
http://localhost:8000/index.php
```

## Default Roles

The platform supports the following user types:

- **Staff/Admin** — manage members, funds, food donors, staff, and view all applications (`dashboard.php`, `staff.php`, `staffprofile.php`)
- **Donor** — register, log in, donate, and track contributions (`donoraccount.php`, `donorprofile.php`)
- **Public Visitor** — browse causes, blogs, events, galleries, and submit adoption/appointment requests without logging in

## Configuration

| File                       | Purpose                                  |
|-----------------------------|-------------------------------------------|
| `databaseconnection.php`    | MySQL database credentials                |
| `phpmailer.php`             | SMTP/email configuration                  |
| `composer.json`             | PHP dependency declarations               |

## Contributing

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add some feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

## License

This project is open source. Add your preferred license (e.g. MIT) here.
