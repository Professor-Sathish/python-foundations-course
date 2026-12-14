## super()

A child class names its parent in brackets. When it needs its own `__init__`, it lets the parent set up the shared data first:

```python
class Faculty(Person):
    def __init__(self, name, department):
        super().__init__(name)         # Person stores the name
        self.department = department   # Faculty adds its own
```

Without `super().__init__(...)`, the parent's setup never runs, and `self.name` is missing.
