# final-db-Assignment
Assignment

# 🏥 Clinic Booking System — Relational Database Project

## 📌 Overview
This project implements a full-featured **Clinic Booking System** using **MySQL**. It models real-world clinic operations including patient registration, doctor management, appointment scheduling, room assignments, and treatment tracking.

## 🧱 Database Structure

### 📂 Database Name
`ClinicBookingSystem`

### 📋 Tables and Relationships

- **Patients**
  - Stores patient details
  - `PatientID` is the primary key

- **Doctors**
  - Stores doctor information and specialties
  - `DoctorID` is the primary key

- **Appointments**
  - Links patients and doctors
  - `AppointmentID` is the primary key
  - Foreign keys: `PatientID`, `DoctorID`

- **Rooms**
  - Each appointment is assigned one room (One-to-One)
  - `RoomID` is the primary key
  - Foreign key: `AppointmentID` (unique constraint)

- **Treatments**
  - Catalog of available treatments
  - `TreatmentID` is the primary key

- **AppointmentTreatments**
  - Junction table for Many-to-Many relationship between Appointments and Treatments
  - Composite primary key: `AppointmentID`, `TreatmentID`

## 🔐 Constraints Used

- `PRIMARY KEY` for unique identification
- `FOREIGN KEY` for referential integrity
- `NOT NULL` to enforce required fields
- `UNIQUE` to prevent duplicate entries (e.g., emails, room numbers)

## 🛠️ How to Use

1. Run the `.sql` file in your MySQL environment.
2. The script will:
   - Create the database
   - Create all necessary tables
   - Define relationships and constraints

## 📁 Deliverables

- `clinic_booking_system.sql` — contains all `CREATE DATABASE`, `CREATE TABLE`, and constraint definitions.

## ✍️ Author
This project was completed as part of a database design assignment focused on normalization, relational modeling, and SQL implementation.

