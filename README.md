# 🚆 Indian Railway Booking System

A console-based **Railway Ticket Booking System** built in Java, developed as an Object-Oriented Programming with Java (OOPJ) semester project. The application simulates real-world railway booking operations including seat allocation, PNR management, ticket cancellation with automatic promotion, and fare calculation with passenger concessions.

---

## 📋 Table of Contents

- [Features](#-features)
- [OOP Concepts Demonstrated](#-oop-concepts-demonstrated)
- [Project Structure](#-project-structure)
- [Class Overview](#-class-overview)
- [Train Catalogue](#-train-catalogue)
- [Fare Structure](#-fare-structure)
- [How to Run](#-how-to-run)
- [Usage Guide](#-usage-guide)
- [Data Persistence](#-data-persistence)
- [Custom Exceptions](#-custom-exceptions)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎟️ **Ticket Booking** | Book tickets for multiple passengers on any available train |
| ❌ **Ticket Cancellation** | Cancel by PNR with automatic RAC/WL promotion |
| 🔍 **PNR Status** | Look up any booking using its PNR number |
| 💺 **Seat Availability** | View real-time remaining seats per coach type |
| 🚉 **Train Search** | Search trains by source and destination |
| 👥 **Passenger Reports** | View all passengers sorted alphabetically |
| 📊 **Revenue Reports** | Breakdown by coach, age sorting, most expensive ticket |
| 🔐 **Admin Mode** | Password-protected admin panel with full booking overview |
| 💾 **Persistence** | Bookings saved to `bookings.dat` and survive restarts |
| 📄 **Ticket Files** | Each ticket is saved as `PNR_<number>.txt` |
| ⚠️ **Low-Seat Alerts** | Background thread alerts when a coach drops below 10% capacity |

---

## 🎓 OOP Concepts Demonstrated

| Concept | Where Used |
|---|---|
| **Inheritance** | `ExpressTrain`, `SuperfastTrain`, `RajdhaniTrain`, `PassengerTrain` extend `Train`; `DivyangPassenger` extends `Passenger` |
| **Abstraction** | Abstract class `Train` with abstract method `displayTrainInfo()` |
| **Interface** | `Bookable` interface implemented by `BookingManager` |
| **Polymorphism** | Method overriding in all train subclasses; overloaded `calculatePrice()` and `assignSeat()` |
| **Encapsulation** | Private fields with controlled access in `SeatManager`, `Ticket`, `Passenger` |
| **Generics** | `BookingQueue<T extends Passenger>` — type-safe queue for passengers |
| **Custom Exceptions** | 5 custom exception classes for precise error handling |
| **Enum** | `CoachType` enum with fields: rate per km, seat count, display name |
| **Streams & Lambdas** | Used in sorting, filtering, grouping, and revenue calculation |
| **Multi-threading** | `SeatAvailabilityMonitor` runs as a daemon thread |
| **Serialization** | `Bookable` state persisted via `ObjectOutputStream` / `ObjectInputStream` |
| **Collections** | `HashMap`, `LinkedList`, `Queue` used throughout |
| **File I/O** | Ticket files and binary booking data saved to disk |

---

## 📁 Project Structure

```
oopj project/
├── RailwayBookingSystem.java   # All source code (single-file project)
├── bookings.dat                # Serialized booking data (auto-generated)
├── PNR_<number>.txt            # Individual ticket files (auto-generated)
└── README.md
```

---

## 🗂️ Class Overview

```
RailwayBookingSystem.java
│
├── Exceptions
│   ├── InvalidAadhaarException       — Aadhaar not 12 digits
│   ├── InvalidDateException          — Journey date in the past / wrong format
│   ├── SeatNotAvailableException     — No confirmed/RAC/WL slot available
│   ├── InvalidPNRException           — PNR not found in system
│   └── InvalidCoachForTrainException — Non-SL coach on a Passenger train
│
├── CoachType (enum)
│   ├── SL  — Sleeper      (₹1/km, 72 seats)
│   ├── 3A  — AC 3 Tier    (₹2/km, 64 seats)
│   ├── 2A  — AC 2 Tier    (₹3/km, 54 seats)
│   └── 1A  — First AC     (₹4/km, 26 seats)
│
├── Bookable (interface)
│   ├── bookTicket()
│   ├── cancelTicket()
│   └── checkAvailability(String)
│
├── Passenger (Serializable)
│   └── DivyangPassenger              — 75% fare concession
│
├── BookingQueue<T extends Passenger> — Generic type-safe queue
│
├── Ticket (Serializable)             — PNR, status, fare breakdown
│
├── TicketPriceCalculator             — Overloaded price methods
│
├── SeatManager                       — Confirmed / RAC / WL seat tracking
│
├── Train (abstract)
│   ├── ExpressTrain
│   ├── SuperfastTrain
│   ├── RajdhaniTrain                 — +20% luxury surcharge
│   └── PassengerTrain                — SL coach only
│
├── SeatAvailabilityMonitor (Thread)  — Background alert every 30 seconds
│
├── BookingManager (implements Bookable)
│   └── All booking, cancellation, PNR, and report logic
│
└── RailwayBookingSystem (main)       — Entry point, menu loop
```

---

## 🚂 Train Catalogue

| # | Train Name | Number | Type | Route |
|---|---|---|---|---|
| 1 | Saurashtra Janta Express | 19218 | Express | Rajkot → Mumbai |
| 2 | Gujarat Express | 19011 | Express | Ahmedabad → Mumbai |
| 3 | Duronto Express | 22955 | Superfast | Rajkot → Mumbai |
| 4 | Rajdhani Express | 12957 | Rajdhani (+20%) | Ahmedabad → Mumbai |
| 5 | Passenger Local | 59201 | Passenger (SL only) | Rajkot → Ahmedabad |

**Route with distances:**

```
Rajkot ──215 km──► Ahmedabad ──110 km──► Vadodara ──150 km──► Surat ──280 km──► Mumbai
                                                                        Total: 755 km
```

---

## 💰 Fare Structure

**Base Fare** = `ratePerKm × distance`

### Coach Rates

| Coach | Code | Rate (₹/km) | Seats |
|---|---|---|---|
| Sleeper | SL | ₹1 | 72 |
| AC 3 Tier | 3A | ₹2 | 64 |
| AC 2 Tier | 2A | ₹3 | 54 |
| First AC | 1A | ₹4 | 26 |

### Concessions Applied Automatically

| Category | Discount |
|---|---|
| Infant (age < 5) | 100% free |
| Child (age 5–11) | 50% off |
| Senior Citizen (age ≥ 60) | 40% off |
| Female passenger in 2A or 1A | Additional 10% off |
| Divyang (disabled) passenger | 75% off |
| Rajdhani Express (all passengers) | +20% luxury surcharge |

### Seat Allocation Priority

```
Available Seats → RAC (10% of coach capacity) → Waiting List (max 20) → FULL
```

On cancellation, passengers are automatically promoted:  
**WL → RAC → CONFIRMED**

---

## ▶️ How to Run

### Prerequisites

- **Java JDK 11 or higher** installed
- Command prompt / terminal

### Compile

```bash
cd "d:\submission\sem 2\oopj project"
javac RailwayBookingSystem.java
```

### Run

```bash
java RailwayBookingSystem
```

---

## 📖 Usage Guide

### Main Menu Options

```
--- MAIN MENU ---
1. Book Ticket
2. Cancel Ticket by PNR
3. Check PNR Status
4. View Remaining Seats
5. Search Trains by Source & Destination
6. View All Passengers (sorted by name)
7. Reports
8. Admin Mode
9. Exit
```

### Booking a Ticket

1. Select a train from the displayed list
2. Enter journey date (format: `DD-MM-YYYY`)
3. Enter coach type: `SL`, `3A`, `2A`, or `1A`
4. Indicate if passenger is Divyang (`yes` / `no`)
5. Enter number of passengers
6. For each passenger: Name, Age, Gender, 12-digit Aadhaar number

### Cancelling a Ticket

- Enter the PNR number shown on your ticket
- The system automatically promotes the next RAC/WL passenger

### Admin Mode

- **Password:** `admin123`
- Shows all PNR numbers, passenger names, coach types, fares, status
- Shows total revenue and Divyang queue count

---

## 💾 Data Persistence

| File | Purpose |
|---|---|
| `bookings.dat` | Binary serialized file — stores all bookings across sessions |
| `PNR_<10digits>.txt` | Human-readable ticket file for each booking |

Bookings are automatically loaded on startup and saved after every booking or cancellation.

---

## ⚠️ Custom Exceptions

| Exception | Trigger |
|---|---|
| `InvalidAadhaarException` | Aadhaar number is not exactly 12 digits |
| `InvalidDateException` | Journey date is in the past or wrong format |
| `SeatNotAvailableException` | No confirmed, RAC, or WL seat available |
| `InvalidPNRException` | PNR number not found in the system |
| `InvalidCoachForTrainException` | Non-SL coach selected for a Passenger train |

---

## 👨‍💻 Project Info

- **Subject:** Object-Oriented Programming with Java (OOPJ)
- **Semester:** 2
- **Language:** Java
- **Paradigm:** Object-Oriented Programming

---

> *This project demonstrates core Java OOP principles including inheritance, polymorphism, abstraction, encapsulation, generics, custom exceptions, streams, multi-threading, serialization, and file I/O — all within a single cohesive application.*
