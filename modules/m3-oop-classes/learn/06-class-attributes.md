## Class attributes

An attribute set on `self` belongs to one object. An attribute written directly in the class belongs to the **class**, and every object shares it:

```python
class Student:
    school = "KG College"   # shared by all students

    def __init__(self, name):
        self.name = name    # one per student
```
