Bus Ticket Reservation System

A full-stack bus ticket reservation application built using Django, React.js, HTML/CSS, JavaScript, and SQL. 
This system allows passengers to book bus tickets securely, select seats in real-time, and provides an admin dashboard for managing buses, routes, schedules, and reservations.

Features

Passenger Features:

Secure JWT-based authentication (login/signup).

Interactive seat selection with real-time availability updates.

Booking validation to prevent double bookings.

Search and filter buses by route, date, and time.

Responsive design for mobile and desktop users.

Admin Features:

Manage buses, routes, schedules, seat pricing, and reservations.

View passenger bookings and generate reports.

Dashboard for easy management and monitoring of operations.

Tech Stack

Frontend: React.js, HTML, CSS, JavaScript

Backend: Django, Django REST Framework

Database: SQL ( / MySQL / SQLite)

Authentication: JWT (JSON Web Tokens)

Deployment: ( Heroku, Render, etc.)

Installation / Setup

Clone the repository: git clone

Navigate to the backend folder and install dependencies: cd backend pip install -r requirements.txt

Apply migrations and start the Django server: python manage.py migrate python manage.py runserver

Navigate to the frontend folder and install dependencies: cd frontend npm install npm start

Open your browser at http://localhost:3000 to view the app.
