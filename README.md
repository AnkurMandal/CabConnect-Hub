# CabConnect Hub

A cab booking backend built with Java and Spring Boot. It exposes REST APIs to register customers, drivers and admins, book trips, assign drivers and calculate fares.

## Tech stack

- Java 8, Spring Boot 2.4
- Spring Data JPA (Hibernate)
- MySQL
- Swagger (Springfox) for API documentation
- JUnit for tests
- Maven

## Features

- **Customers:** register, book a trip, complete a trip, cancel a trip
- **Drivers:** register (a cab is created with a default rate of 10 per km), mark the cab unavailable
- **Admins:** register, update password, list all customers and drivers
- **Trip booking:** assigns the first driver whose cab is free, marks the cab as busy, and sets the trip status to `CONFIRMED`
- **Fare calculation:** on completion, the bill is the cab's per-km rate multiplied by the trip distance, and the cab becomes available again
- **Cancellation:** sets the trip to `CANCELED`, clears the bill and frees the cab

## Project structure

```
src/main/java/com/driver
├── controllers   REST endpoints (Admin, Customer, Driver)
├── services      Business logic (interfaces + impl)
├── repository    Spring Data JPA repositories
└── model         Entities: Admin, Customer, Driver, Cab, TripBooking, TripStatus
```

## Data model

- `Driver` 1:1 `Cab`
- `Customer` 1:N `TripBooking`
- `Driver` 1:N `TripBooking`

## API endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/customer/register` | Register a customer |
| DELETE | `/customer/delete` | Delete a customer |
| POST | `/customer/bookTrip` | Book a trip (customerId, fromLocation, toLocation, distanceInKm) |
| DELETE | `/customer/complete` | Complete a trip and calculate the fare |
| DELETE | `/customer/cancelTrip` | Cancel a trip |
| POST | `/driver/register` | Register a driver with a cab |
| DELETE | `/driver/delete` | Delete a driver |
| PUT | `/driver/status` | Mark the driver's cab as unavailable |
| POST | `/admin/register` | Register an admin |
| PUT | `/admin/update` | Update an admin's password |
| DELETE | `/admin/delete` | Delete an admin |
| GET | `/admin/listOfCustomers` | List all customers |
| GET | `/admin/listOfDrivers` | List all drivers |

## Run locally

1. Create a MySQL database named `uber`.
2. Set your MySQL username and password in `src/main/resources/application.properties`.
3. Run:

```bash
./mvnw spring-boot:run
```

4. Open the Swagger UI at `http://localhost:8080/swagger-ui.html`.
