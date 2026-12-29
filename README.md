### Problem
The application crashes when an empty string is passed to the input handler.

### Steps to reproduce
1. Open the application.
2. Submit an empty input.
3. Observe the error.

### Expected behavior
The application should handle empty input gracefully instead of crashing.

### Suggested fix
Add an early validation check before processing the input:

```python
def process_input(value):
    if not value or not value.strip():
        return None

    return value.strip()
```

### Environment
- Python 3.x
- Windows 11
