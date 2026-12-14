## Printing an object: __str__

Printing an object normally shows something like `<__main__.Student object at 0x…>`. Define `__str__` to choose the text. It must **return** a string:

```python
class Student:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return f"Student {self.name}"

print(Student("Asha"))   # Student Asha
```
