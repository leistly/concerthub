# ConcertHub

A full-stack concert ticketing and event management web application built with PHP, MySQL, and JavaScript. ConcertHub manages end-to-end event operations across three role-based portals: **Customers**, **Event Organizers**, and **Administrators**.

**Live Application:** [concerthub.argy.host](https://concerthub.argy.host)

> **Note:** Source code is kept private to protect deployment configurations and live business logic. This repository showcases the platform's architecture, features, and interface previews.

---

## Screenshots

### Public Event Discovery & Landing Page
![Landing Page](screenshots/landing-page.png)

### Customer Dashboard & Digital Ticket Pass
![Customer Tickets](screenshots/customer-tickets.png)

### Organizer Dashboard & Gate Ticket Scanner
![Organizer Portal](screenshots/organizer-portal.png)

### Admin Control Panel & Financial Overview
![Admin Dashboard](screenshots/admin-dashboard.png)

---

## Core Features

### Customer Experience
* **Event Browsing:** Explore upcoming concerts with event banners, schedules, and venue/seating maps.
* **Reservation & Checkout:** Temporary seat/ticket locking during checkout with integrated payment confirmation and itemized digital receipts.
* **Digital Event Passes:** Instant access to scannable event passes and order history from the customer dashboard.

### Event Organizer Portal
* **Event Publishing:** Create and manage concert listings with custom banners, venue layouts, and ticket tiers.
* **Gate Entry Scanner:** Built-in ticket verification scanner for validating attendee passes at the venue.
* **Sales & Payouts:** Monitor ticket sales performance and manage organizer payout requests.

### Admin Control Panel
* **Platform Analytics:** Centralized overview of total ticket sales, revenue, active events, and user activity.
* **User & Event Moderation:** Full management over customer accounts, organizer verification documents, and published events.
* **Ticket Support & Audit Logs:** Look up or update individual tickets and track system-wide activity logs.

### Security & Notifications
* **Role-Based Access Control:** Separate authentication flows and protected dashboards for customers, organizers, and admins.
* **Automated Email Workflows:** Account verification and token-based password recovery powered by PHPMailer.

---

## Tech Stack

* **Backend:** PHP
* **Database:** MySQL / MariaDB
* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **Integrations:** PHPMailer (SMTP transactional emails), SweetAlert2 (interactive UI alerts)
