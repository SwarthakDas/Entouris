# Cab Booking Platform - Overview

## Project Overview

This project aims to design and develop a cab booking platform backend using Python. It focuses on building a scalable, modular, and reliable system that handles core functionalities such as user and driver management, cab booking, real-time trip tracking, fare calculation, payments, and trip management.

The goal is to explore and implement real-world backend engineering concepts, including REST APIs, database design, authentication, system architecture, and asynchronous processing.

## Basic Flow

![alt text](image.png)

### 1. Ride Requested
- Passenger submits a ride request with pickup and drop-off locations.
- System validates the request and checks passenger availability.
- A new ride record is created with `REQUESTED` status.

### 2. Driver Found
- System searches for available drivers near the pickup location.
- Matching drivers are identified based on proximity and availability.
- Ride requests are sent to eligible drivers.

### 3. Ride Accepted
- Driver accepts the ride request.
- System assigns the driver to the passenger's ride.
- Ride status is updated to `ACCEPTED`.

### 4. Trip Started
- Driver reaches the pickup location and picks up the passenger.
- Driver initiates the trip through the system.
- Ride status changes to `IN_PROGRESS`.

### 5. Trip Completed
- Driver reaches the passenger's destination.
- Trip details and total distance are recorded.
- Ride status is updated to `COMPLETED`.

### 6. Payment
- Final fare is calculated based on distance, duration, and applicable charges.
- Passenger completes the payment through the selected payment method.
- Payment status and transaction details are recorded.

### 7. Rate Driver
- Passenger is prompted to rate the driver after trip completion.
- Feedback and ratings are submitted and stored.
- Driver's overall rating is updated.

### 8. Cancelled
- Passenger can cancel a ride before the trip begins.
- System updates the ride status to `CANCELLED`.
- Applicable cancellation charges are calculated, if any.

### 9. Ride Denied
- Driver can reject an incoming ride request.
- System records the rejection and updates the request accordingly.
- Another eligible driver can be approached for the same ride.

## Backend Architecture

The system will be divided into two independent backends, each responsible for a specific type of user and its associated operations.

### 1. User Backend (Passenger)
- Handles user registration, authentication, and profile management.
- Manages ride booking, cancellation, trip tracking, and payment operations.
- Allows passengers to view ride history, fare details, and driver ratings.

### 2. Driver Backend
- Handles driver registration, authentication, and profile management.
- Manages driver availability, incoming ride requests, and ride acceptance or rejection.
- Handles trip status updates, earnings, and passenger-related ride information.