## __init__ and self

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

asha = Student("Asha", [80, 90])
print(asha.name)   # Asha
```

`__init__` runs automatically when an object is created. `self.name = name` stores the value **inside this object**. You don't pass `self`: Python does.
