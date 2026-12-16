# Bookstore Objects

A small Python object-oriented programming exercise that models two bookstore items: books and coffee. `Book` validates page counts and can print a page-turn message. `Coffee` validates its size and can print a tip message while increasing its price by one.

## Requirements

- Python 3.8.13
- Pipenv

## Setup

```console
pipenv install
```

## Usage

```python
from lib.book import Book
from lib.coffee import Coffee

book = Book("And Then There Were None", 272)
book.turn_page()

coffee = Coffee("Large", 3.50)
coffee.tip()
print(coffee.price)  # 4.50
```

`Book.page_count` must be an integer. `Coffee.size` must be `Small`, `Medium`, or `Large`. Assigning an invalid value prints a validation message. Calling `tip()` increases `Coffee.price` by 1.

## Tests

Run the full test suite from the repository root:

```console
pipenv run pytest
```

Or run the class tests individually:

```console
pipenv run pytest -q lib/testing/book_test.py
pipenv run pytest -q lib/testing/coffee_test.py
```

## Screenshot

This project is a command-line Python class library and has no graphical interface to capture. The usage example above shows its supported interactions.

## Project Structure

- `lib/book.py`: `Book` class
- `lib/coffee.py`: `Coffee` class
- `lib/testing/`: tests for both classes
