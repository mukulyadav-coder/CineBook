# CineBook — Movie Ticket Booking Web Application

A fresh multi-page cinematic ticket-booking project built with Java 21, Spring Boot, Thymeleaf, HTML/CSS/JS, Spring Data JPA and H2.

## Pages included
- Home / featured and upcoming movies
- Movie catalogue with search
- Movie details
- Cinema, city, date and showtime selection
- Interactive seat selection (₹300 per seat demo pricing)
- Checkout and booking confirmation
- Booking history with email lookup and cancellation
- Sign in, registration and profile screens

## Requirements
- JDK 21
- Apache Maven 3.9+

## Run on Windows PowerShell
1. Extract the ZIP.
2. Open the `CineBook` folder in VS Code.
3. Verify Java: `java -version`
4. Run: `mvn spring-boot:run`
5. Open http://localhost:8080

If Maven is not on PATH, run using its full path, for example:
`& "C:\path\to\apache-maven\bin\mvn.cmd" spring-boot:run`

## Database
H2 file database is stored in `./data/cinebookdb`. H2 console: http://localhost:8080/h2-console
JDBC URL: `jdbc:h2:file:./data/cinebookdb` | User: `sa` | Password: blank

## Important demo notes
- Authentication screens use a lightweight session-based demo login; this is not production-grade security.
- Checkout records a booking but does not charge money. No live payment gateway is connected.
- Theatre/showtime catalogue and seat availability are demo data; seat reservations are not concurrency-locked.
- Movie poster/backdrop images are loaded from TMDB image URLs and require internet access.
