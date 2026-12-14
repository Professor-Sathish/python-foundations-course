## Composition: "has a"

When one thing **has** another, store it as an attribute instead of inheriting:

```python
class Student:
    def __init__(self, name, address):
        self.name = name
        self.address = address   # a Student has an Address
```

Use inheritance for "is a" and composition for "has a".
