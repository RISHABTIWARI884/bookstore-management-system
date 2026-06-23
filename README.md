# Bookstore Management System

A Spring Boot REST API for managing books in a bookstore using MySQL database.

## Features

- Add New Book
- Get All Books
- Get Book By ID
- Update Book Details
- Delete Book
- MySQL Database Integration
- Spring Data JPA

## Technologies Used

- Java 17
- Spring Boot
- Spring Data JPA
- MySQL
- Maven
- Git & GitHub

## API Endpoints

| Method | Endpoint | Description |
|----------|------------|-------------|
| POST | /api/books | Add Book |
| GET | /api/books | Get All Books |
| GET | /api/books/{id} | Get Book By ID |
| PUT | /api/books/{id} | Update Book |
| DELETE | /api/books/{id} | Delete Book |

## Sample JSON

```json
{
  "title": "Java Basics",
  "author": "Rishab Tiwari",
  "genre": "Programming",
  "isbn": "123456789",
  "price": 499.99,
  "stockQuantity": 10
}
```

## Database

MySQL Database: bookstore

## Author

Rishab Tiwari
