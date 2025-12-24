
# Vehicle Rental System - Database Design & SQL Queries

## Overview & Objectives

This project focuses on designing and implementing a simple Vehicle Rental System database using SQL. The primary objective of this project is to demonstrate how multiple database tables are connected through Primary Keys and Foreign Keys to maintain data integrity and represent real-world relationships.The project clearly explains ERD relationships such as One-to-One (1:1), One-to-Many (1:N), and Many-to-One (M:1) using practical examples from a vehicle rental scenario.

#### 🌐 [ERD Design Link](https://drawsql.app/teams/ph-hero-1/diagrams/vehicle-rental-system-database)

## Database Structure & Logic

### Tables Overview

- **Users**: Contains data about system users including administrators and customers. Each user has a unique email along with contact details.
- **Vehicles**: Stores information about vehicles, including their registration number, type (car, bike, truck), and availability status.
- **Bookings**: Tracks rental activities, linking users to vehicles with rental periods, booking status, and total cost.

### Relationships Between Tables

- **User → Rentals (1:N)**: A single user can make multiple rentals.
- **Vehicle → Rentals (1:N)**: Each vehicle may be rented multiple times.
- **Rental → User & Vehicle (M:1)**: Each rental record is linked to one user and one vehicle.

## SQL Queries Documentation

The following queries are implemented in `queries.sql`:

1.  **JOIN**: Retrieving Complete Rental Information (JOIN)

```sql
SELECT 
    b.booking_id,
    u.name AS customer_name,
    v.name AS vehicle_name,
    b.start_date,
    b.end_date,
    b.status
FROM bookings b
INNER JOIN users u ON b.user_id = u.user_id
INNER JOIN vehicles v ON b.vehicle_id = v.vehicle_id;
```

#### Explanation: This query fetches detailed information about all bookings by joining the Bookings, Users, and Vehicles tables. It shows each booking’s ID, the name of the customer who made the booking, the vehicle name, the rental start and end dates, and the current booking status.

2.  **EXISTS**: Vehicles That Haven’t Been Rented (EXISTS)

```sql
SELECT 
    *
FROM vehicles v
WHERE NOT EXISTS (
    SELECT 1 
    FROM bookings b 
    WHERE b.vehicle_id = v.vehicle_id
) ORDER BY v.vehicle_id;
```

#### Explanation: This query lists all vehicles that have never been booked. It checks each vehicle in the Vehicles table and looks for any matching entries in the Bookings table.

3.  **WHERE**: Available Vehicles of a Specific Type (WHERE)

```sql
SELECT 
    *
FROM vehicles v
WHERE v.type = 'car'
  AND status = 'available';
```

#### Explanation: This query retrieves all vehicles that are currently available and of type Car. It filters the Vehicles table based on two conditions: status must be 'Available' and type must be 'Car'.

4.  **GROUP BY & HAVING**: Vehicles with More Than Two Rentals (GROUP BY & HAVING)

```sql
 SELECT 
    v.name AS vehicle_name,
    COUNT(b.booking_id) AS total_bookings
FROM vehicles v
LEFT JOIN bookings b ON v.vehicle_id = b.vehicle_id
GROUP BY v.vehicle_id, v.name
HAVING COUNT(b.booking_id) > 2;
```

#### Explanation: This query counts how many times each vehicle has been booked. It joins the Bookings table with the Vehicles table to get the vehicle names. The result lists the name of each vehicle along with the number of bookings, showing only those that are booked more than twice.
