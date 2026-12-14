## Methods use self

Every method takes `self` first, and reaches the object's data through it:

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def average(self):
        return sum(self.marks) / len(self.marks)
```

:::callout{type="warning" title="Forgetting self"}
`def average():` without `self`, or `marks` instead of `self.marks`, are the two most common mistakes here.
:::
