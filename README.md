# ConcertHub

A full-stack web application for discovering concerts, booking tickets, managing live events, and validating entry passes. Built with PHP, MySQL, and JavaScript, ConcertHub supports end-to-end event operations across three dedicated user roles: **Customers**, **Organizers**, and **Administrators**.

**Live Demo:** [concerthub.argy.host](https://concerthub.argy.host)

---

## Key Features

### Customer Portal (`/customer`)
* **Event Discovery:** Browse upcoming concerts with event banners, schedules, and venue/seating maps.
* **Reservation & Checkout Flow:** Temporary ticket reservation locking (`release_reservation.php`), checkout processing, and integrated mock payment simulation.
* **Digital Tickets & Receipts:** Instant generation of digital event passes (`ticket_pass.php`) and itemized purchase receipts (`receipt.php`).
* **Account Management:** Manage personal profiles, view active and past tickets, and contact event support.

### Organizer Portal (`/organizer`)
* **Event Management:** Create, edit, and control event publication statuses with custom event banners and venue maps.
* **Gate Ticket Scanner:** Real-time ticket validation interface (`organizer_scan.php`) for verifying attendee passes at venue entry.
* **Financials & Payouts:** Track ticket sales performance and manage organizer payout requests.
* **Organizer Onboarding:** Submit business/identity verification documents (`uploads/documents`) and manage organizer profiles.

### Admin Portal (`/admin`)
* **Platform Oversight:** Centralized dashboard monitoring platform-wide ticket volume, revenue, and user activity.
* **User & Event Moderation:** Full CRUD management for user accounts, organizer approvals, and listed events.
* **Ticket Support Tools:** Search, inspect, and update individual ticket records directly from the admin panel.
* **Finances & Audit Logs:** Track platform financial records and monitor system activity logs.

### Authentication & Notifications
* **Account Security:** User registration, email verification (`verify.php`, `resend_verification.php`), and token-based password reset workflows.
* **Automated Emails:** Transactional email delivery powered by **PHPMailer** (`SMTP` / `OAuth`).
* **Interactive UI Feedback:** Custom-themed alerts and confirmation modals powered by **SweetAlert2**.

---

## Tech Stack

* **Backend:** PHP (Procedural / Modular Architecture)
* **Database:** MySQL / MariaDB
* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Libraries & Integrations:**
  * [PHPMailer](https://github.com/PHPMailer/PHPMailer) — SMTP transactional emails & verification
  * [SweetAlert2](https://sweetalert2.github.io/) — Custom themed notifications & alerts

---

## Project Structure

```text
concerthub/
├── admin/                  # Admin dashboard, user/event CRUD, ticket lookup, finances & logs
├── customer/               # Customer dashboard, checkout, mock payment, receipts & ticket passes
├── organizer/              # Organizer dashboard, event creation, ticket scanner & payouts
├── phpmailer/              # PHPMailer library for SMTP email delivery
├── uploads/                # Uploaded media (event banners, venue maps, profile pics, verification docs)
├── db_connect.php          # Database connection configuration
├── mailer.php              # Email helper and SMTP configuration
├── sweetalert_theme.php    # Custom SweetAlert2 styling and alert wrappers
├── index.php               # Public landing page and event showcase
├── login.php               # User authentication
├── signup.php              # New account registration
├── verify.php              # Email address verification
├── forgot_password.php     # Password recovery request
├── reset_password.php      # Password reset handler
└── script.js               # Global client-side scripts
