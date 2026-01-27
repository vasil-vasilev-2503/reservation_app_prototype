# Reservation System Prototype

![React](https://img.shields.io/badge/Frontend-React-blue)
![Node.js](https://img.shields.io/badge/Backend-Node.js-green)
![MySQL](https://img.shields.io/badge/Database-MySQL-orange)
![Auth](https://img.shields.io/badge/Auth-Password-success)
![Status](https://img.shields.io/badge/Status-Prototype-yellow)

A full-stack prototype web application for managing user-specific reservations with date-based availability.

---

## Tech Stack

- Frontend: React
- Backend: Node.js (Express)
- Database: MySQL

---

## Features

### Users

- User registration and password-based login
- Passwords stored securely using hashing
- Users can log out and change their password

### Reservations

- Date-based reservations using a DatePicker component
- Reserved dates are stored as date intervals in the database
- The interface dynamically excludes already reserved dates
- Reservations are linked to individual users

---

## Security and Limitations

- Password-based authentication only
- Prototype/demo project; does not include advanced security features such as:
  - Role-based access control (admin panel)
  - JWT-based authentication
  - SQL query abstraction (e.g. Knex.js)
  - Two-factor authentication
- Designed to demonstrate functionality rather than production-grade security

---

## Screenshots

### Login and Registration

![Login Form](screenshots/login_form.png)
![Register Form](screenshots/register_form.png)

### Profile Page

Users can log out and change their password.

![Profile Page](screenshots/profile_page.png)

### Reservation Page (Date Picker)

![Date Picker](screenshots/booking_page.png)
![Date Picker Excluded Dates](screenshots/booking_page_after_reservation.png)

---

## Project Structure

- frontend/   React application
- backend/    Node.js (Express) API
- screenshots Demo images for README
- README.md   Project documentation
- .gitignore  Node.js and environment exclusions
