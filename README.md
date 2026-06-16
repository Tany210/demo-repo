# demo-repo

A small Python utility library for common string operations.

## Functions

- `reverse(s)` — reverses a string
- `is_palindrome(s)` — checks if a string reads the same forwards and backwards
- `word_count(s)` — counts the number of words in a string

## Usage

```python
from utils import reverse, is_palindrome, word_count

print(reverse("hello"))        # "olleh"
print(is_palindrome("racecar")) # True
print(word_count("hello world")) # 2
```

## Running Tests

```
python -m pytest tests/
```
