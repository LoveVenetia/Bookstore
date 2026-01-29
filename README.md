# Bookstore

Spring Boot application for managing a bookstore.

## Project Structure
- `BookstoreApplication.java` - Main application class
- `domain/Book.java` - Book model class with attributes: title, author, publicationYear, isbn, price
- `web/BookController.java` - Controller handling GET request to /index

## Running the Application
```bash
./mvnw spring-boot:run
```

Access the application at: http://localhost:8080/index
