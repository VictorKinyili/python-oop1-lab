# Bookstore OOP Lab

A Python object-oriented programming project that models `Book` and `Coffee` items for a bookstore. This application demonstrates class initialization, property getters and setters for input validation, and custom instance methods.

## Features

### `Book` (`lib/book.py`)
* **Attributes:** `title` and `page_count`
* **Validation:** Uses a `@property` setter to verify that `page_count` is an integer, printing `"page_count must be an integer"` if given an invalid type.
* **Methods:** `turn_page()` prints `"Flipping the page...wow, you read fast!"`.

### `Coffee` (`lib/coffee.py`)
* **Attributes:** `size` and `price`
* **Validation:** Uses a `@property` setter to verify that `size` is `"Small"`, `"Medium"`, or `"Large"`, printing `"size must be Small, Medium, or Large"` otherwise.
* **Methods:** `tip()` prints `"This coffee is great, here's a tip!"` and increases `price` by `1`.

## Setup and Testing

1. Install dependencies and start the virtual environment:
   ```bash
   pipenv install
   pipenv shell
   ```

2. Run the test suite:
   ```bash
   pytest -x
   ```

## Completed Work

![Passing Pytest Results](test_results.png)