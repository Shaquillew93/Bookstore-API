# Bookstore API

A RESTful API for managing a bookstore, built with Node.js and Express. Supports full CRUD operations on a collection of books.

## Tech Stack
- Node.js
- Express.js

## Features

- Access all books
- Get a single book by ID
- Add a new book
- Update an existing book
- Delete a book

### Installation
1. Clone the repo:
git clone https://github.com/Shaquillew93/Bookstore-API.git

2. Navigate into the project folder:
cd Bookstore-API

3. Install dependencies:
npm install

4. Start the servers:
node server.js

5. Server runs at http://localhost:3000

## API Endpoints

| Method | Endpoint   | Description          |
| GET    | /books     | Get all books        |
| POST   | /books/:id | Get all books by ID  |
| PUT    | /books/:id | Update a book        |
| Delete | /books/:id | Delete a book        |

## Example Request Body (POST / PUT)
{
    "title": "Clean Code",
    "Author": "Robert C. Martin",
    "Genre": "Tech"
}

## Note

- Data is stored in memory and resets when the server restarts