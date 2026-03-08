# 🩸 Blood Bank & Donor Portal (BBDP)

A web-based Blood Bank and Donor Management System built with PHP and MySQL. The portal connects blood donors with those in need, streamlining the process of blood donation, donor registration, and emergency blood requests.

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Modules](#modules)
- [Tech Stack](#tech-stack)
- [Requirements](#requirements)
- [Installation & Setup](#installation--setup)
- [Project Structure](#project-structure)
- [Default Admin Credentials](#default-admin-credentials)

---

## About the Project

The Blood Bank & Donor Portal is designed to automate and digitize blood bank operations. It allows hospitals, patients, and donors to connect efficiently — reducing delays in finding compatible blood donors during emergencies.

**Key goals:**
- Automate blood bank record management
- Enable fast search for donors by blood group and location
- Provide transparency in the blood donation process
- Reduce deaths due to unavailability of blood during medical emergencies

---

## Features

- Admin dashboard with summary statistics (total donors, blood groups, enquiries)
- Blood group management (add/delete)
- Donor registration and management
- Blood request system
- Donor search by blood group and city
- Contact/enquiry management
- Password recovery for admin and donors
- Download/export donor records
- Responsive UI built with Bootstrap

---

## Modules

### 👨‍💼 Admin Module
- View dashboard summary (blood groups, donors, enquiries)
- Add and delete blood groups
- View, hide, and delete donor records
- Manage blood requests received by donors
- Manage contact us queries
- Manage website pages and contact information
- Update profile and change password

### 🩸 Donor Module
- Register and create a donor profile
- View and update personal profile
- View blood requests received
- Change password / forgot password
- Browse other donors and contact them

### 👤 User / Blood Seeker Module
- Browse the donor list
- Search donors by city and blood group
- Contact donors directly
- Submit blood requests via contact form

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Bootstrap 3, jQuery |
| Backend | PHP 5.6+ |
| Database | MySQL |
| Web Server | Apache (XAMPP/WAMP recommended) |
| Icons | Font Awesome |
| Tables | jQuery DataTables |

---

## Requirements

**Server Side:**
- PHP 5.6 or above
- MySQL database
- Apache web server
- RAM: 1 GB minimum
- Hard Disk: 20 GB minimum
- Processor: 2.0 GHz minimum

**Client Side:**
- Any modern web browser (Google Chrome recommended)
- RAM: 512 MB minimum
- Hard Disk: 10 GB minimum
- Processor: 1.0 GHz minimum

---

## Installation & Setup

1. **Clone or download** the project into your web server's root directory:
   ```
   htdocs/Bloodportal/     (for XAMPP)
   www/Bloodportal/        (for WAMP)
   ```

2. **Start Apache and MySQL** from your XAMPP/WAMP control panel.

3. **Create the database:**
   - Open [phpMyAdmin](http://localhost/phpmyadmin)
   - Create a new database named `bloodportal`
   - Import the provided SQL file (if included) to set up the tables

4. **Configure the database connection:**
   Open `admin/includes/config.php` and update the credentials if needed:
   ```php
   define('DB_HOST', 'localhost');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'bloodportal');
   ```

5. **Access the application:**
   - Main site: `http://localhost/Bloodportal/`
   - Admin panel: `http://localhost/Bloodportal/admin/`

---

## Project Structure

```
Bloodportal/
├── about.php                  # Public about us page
├── admin/
│   ├── index.php              # Admin login
│   ├── dashboard.php          # Admin dashboard
│   ├── add-bloodgroup.php     # Add blood group
│   ├── add-donor.php          # Add new donor
│   ├── donor-list.php         # View all donors
│   ├── blood-requests.php     # View blood requests
│   ├── download-records.php   # Export donor records
│   ├── change-password.php    # Change admin password
│   ├── forgot-password.php    # Password recovery
│   ├── includes/
│   │   ├── config.php         # Database configuration
│   │   ├── header.php         # Common header
│   │   └── leftbar.php        # Sidebar navigation
│   ├── css/                   # Admin stylesheets
│   ├── js/                    # Admin JavaScript
│   ├── fonts/                 # Icon fonts
│   └── img/                   # Admin images
```

---

## Default Admin Credentials

> ⚠️ **Change these immediately after first login.**

| Field | Value |
|-------|-------|
| Username | `admin` |
| Password | `admin123` *(check your SQL import or set up during DB configuration)* |

---

## ⚠️ Security Notes

- Passwords are stored using **MD5 hashing** — consider upgrading to `password_hash()` / `password_verify()` for production use.
- Sanitize and validate all user inputs before production deployment.
- Change default database credentials before deploying to a live server.
- Enable HTTPS on production environments.
