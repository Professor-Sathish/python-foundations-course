## Properties

A **property** looks like an attribute but is worked out by a method each time you read it. Put `@property` above the method:

```python
class Student:
    def __init__(self, marks):
        self.marks = marks

    @property
    def average(self):
        return sum(self.marks) / len(self.marks)

print(Student([80, 90]).average)   # 85.0, no brackets
```
