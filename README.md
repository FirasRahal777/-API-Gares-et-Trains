# Train Stations & Trains API

REST API for managing train stations (gares) and trains, with a web dashboard to test the endpoints.

- CRUD for stations and trains (26 endpoints)
- Search by city, region, station and upcoming departures
- Station statistics and trip duration

**Stack:** Java 17, Spring Boot 3, Spring Data JPA, MySQL

## Run
Create a MySQL database named `rahal`, then:

```bash
export DB_USER=your_user DB_PASSWORD=your_password
./mvnw spring-boot:run
```

Dashboard: http://localhost:8787

<img width="1919" height="867" alt="Image" src="https://github.com/user-attachments/assets/b37ebfdd-3565-41c0-9194-30b967d140b8" />
