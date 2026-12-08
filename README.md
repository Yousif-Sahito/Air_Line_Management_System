# Airline Management System

A Java SE desktop application for managing airline passenger and flight records through a Swing interface backed by MySQL and JDBC.

## Main workflows

- User login and account registration
- Passenger records and profile updates
- Flight schedule management and booking
- Ticket cancellation and booking history
- Payment and passenger-detail views

## Technology

- Java SE, Swing, and AWT
- MySQL database
- JDBC using MySQL Connector/J

## Requirements

- JDK compatible with the source files
- MySQL server
- MySQL Connector/J on the application classpath

## Setup

1. Create a development database and review/import `airline_backened_code.sql`.
2. Configure the local JDBC connection in `ConnectionClass.java`. Keep database credentials local and never commit real passwords.
3. Open the Java sources in an IDE, add the MySQL JDBC driver, and run the application's entry point (`HomePage.java`).

No Maven or Gradle build file is included; add the JDBC driver and compile/run configuration through your IDE or Java classpath. Database schema and application behavior should be verified against your local MySQL setup before deployment.
