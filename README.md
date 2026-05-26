# Joseoh-Peter-Bellon-905005273
Object Oriented Programming Method 2


[app.py](https://github.com/user-attachments/files/28241305/app.py)
from fastapi import FastAPI, HTTPException
from typing import List
from pydantic import BaseModel

app = FastAPI(title="Limkokwing Library Management API")

# Data Models

class Book(BaseModel):
    id: int
    title: str
    author: str
    available: bool = True

# Database

books_db: List[Book] = []

# Routes

# Root route (fixes 404)
@app.get("/")
def home():
    return {"message": "Library API is running successfully"}

# Get all books
@app.get("/books", response_model=List[Book])
def get_books():
    return books_db

# Add a book
@app.post("/books", response_model=Book)
def add_book(book: Book):
    for b in books_db:
        if b.id == book.id:
            raise HTTPException(status_code=400, detail="Book already exists")
    books_db.append(book)
    return book

# Get one book
@app.get("/books/{book_id}", response_model=Book)
def get_book(book_id: int):
    for book in books_db:
        if book.id == book_id:
            return book
    raise HTTPException(status_code=404, detail="Book not found")

# Update book
@app.put("/books/{book_id}", response_model=Book)
def update_book(book_id: int, updated_book: Book):
    for index, book in enumerate(books_db):
        if book.id == book_id:
            books_db[index] = updated_book
            return updated_book
    raise HTTPException(status_code=404, detail="Book not found")

# Delete book
@app.delete("/books/{book_id}")
def delete_book(book_id: int):
    for book in books_db:
        if book.id == book_id:
            books_db.remove(book)
            return {"message": "Book deleted"}
    raise HTTPException(status_code=404, detail="Book not found")
