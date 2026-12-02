# Online Movie Booking System

A web-based movie booking system built with Java (JSP & Servlets) and MySQL.

## Features
- Browse movies and upcoming movies
- Seat selection and booking
- Payment handling
- Offers and customer feedback
- Admin panel (manage movies, offers, bookings, payments, feedback)

## Tech Stack
- Java, JSP, Servlets
- JDBC (DAO pattern)
- MySQL
- Apache Tomcat

## Database
Tables: `movies`, `bookings`, `booking_seats`, `movie_seats`, `payments`, `admin`
The app uses a Tomcat JNDI DataSource named `jdbc/MovieDB`.

## Note
This repository contains the source code (`java/` and `jsps/`). Database scripts and server configuration files are not included.
Passwords are stored in plain text (academic project only).

## Academic Context
Year 2 Semester 1 – SLIIT university project
