# 🎟️ Movie Ticket Booking System

A comprehensive console-based Ticket Booking System developed in **Java** that simulates real-world ticket reservation and event management operations using **file handling, booking management, seat allocation, revenue tracking, input validation, and persistent data storage**.

The system provides separate **Customer** and **Administrator** functionalities, allowing users to browse shows, book tickets, print tickets, and manage reservations while enabling administrators to manage shows, monitor bookings, and generate revenue reports.

---

# ✨ Features

## 👤 Customer Module

* Explore all available shows
* Book tickets for selected shows
* Real-time seat availability verification
* View personal booking history
* Print ticket details
* Automatic fare calculation
* Mobile number-based booking retrieval

## 👨‍💼 Administrator Module

* Hidden administrative access panel
* Add new shows
* Delete existing shows
* View all available shows
* View customers for a specific show
* Generate revenue reports
* Monitor show occupancy and bookings

---

# 💾 File Handling

The project uses text files for persistent data storage and booking management.

### Files Used

| File Name      | Purpose                                                                                      |
| -------------- | -------------------------------------------------------------------------------------------- |
| `shows.txt`    | Stores show details such as Show ID, Name, Date, Time, Price, and Available Seats            |
| `bookings.txt` | Stores customer booking information including Mobile Number, Name, Show ID, and Seats Booked |

---

# 🎫 Ticket Management Features

The system automates ticket reservation and management operations:

* Show-wise seat tracking
* Automatic seat count updates after booking
* Ticket generation with booking details
* Multiple show support
* Customer booking management
* Revenue calculation per show

---

# 📊 Revenue Reporting

The system generates detailed revenue reports containing:

* Show ID
* Show Name
* Revenue Generated per Show
* Total Revenue Across All Shows

Revenue is automatically calculated based on:

```text
Revenue = Seats Booked × Ticket Price
```

---

# 🔒 Validation & Error Handling

The project includes extensive validation and exception handling:

* Invalid Show ID detection
* Duplicate Show ID prevention
* Mobile number validation
* Seat availability verification
* Invalid ticket quantity prevention
* Negative price validation
* Negative seat count validation
* File access error handling
* Booking record validation
* Administrative operation validation

---

# 📋 Booking Workflow

### Customer Booking Process

1. Explore Available Shows
2. Select Show ID
3. Enter Contact Number
4. Enter Customer Name
5. Enter Number of Seats
6. Verify Seat Availability
7. Confirm Booking
8. Update Seat Inventory
9. Store Booking Record
10. Print Ticket

---

# 🧠 Concepts Used

* Object-Oriented Programming (OOP)
* File Handling
* Exception Handling
* Collections Framework (`ArrayList`)
* Data Persistence
* Input Validation
* Revenue Calculation Logic
* Record Management Systems
* Console-Based User Interface Design
* Menu-Driven Application Development

---

# 🛠️ Technologies Used

* Java
* Java Collections Framework
* Java File Handling APIs
* BufferedReader
* BufferedWriter
* FileReader
* FileWriter
* Scanner Class

---

# 🚀 How to Run

## Compile the Program

```bash
javac MOVIE_TICKET_BOOKING.java
```

## Run the Program

```bash
java MOVIE_TICKET_BOOKING
```

---

# 📁 Required Files

Ensure the following files are present in the project directory before execution:

* `shows.txt`
* `bookings.txt`

If the files do not exist, create them manually before running the program.

---

# 🎯 Learning Outcomes

This project helped in understanding practical implementations of:

* Ticket Reservation Systems
* Booking Management Logic
* File-Based Database Simulation
* Revenue Management Systems
* Record Processing Techniques
* Data Persistence Mechanisms
* Exception Handling Strategies
* Console Application Development
* Administrative Control Systems

---

# 📸 Sample Features Demonstrated

### Customer Operations

* Explore Shows
* Book Tickets
* View Bookings
* Print Tickets

### Admin Operations

* Add Shows
* Delete Shows
* View Customers
* Generate Revenue Reports

---

# 👨‍💻 Developed By

## Rahul Gupta

---

# 📖 Project Overview

This project was developed as a practical implementation of a real-world Ticket Booking and Event Management System using Java. The objective was to simulate ticket reservation operations while gaining hands-on experience in file handling, booking workflows, seat management, revenue tracking, and software design principles.

The project demonstrates how core Java concepts can be used to build a complete reservation management application without relying on external databases, making it an excellent learning exercise in system design, data management, and application development.

---
