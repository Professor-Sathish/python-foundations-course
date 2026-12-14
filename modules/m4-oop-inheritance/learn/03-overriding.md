## Overriding a method

A child class can define a method with the same name as its parent's. Child objects use the child's version:

```python
class Person:
    def introduce(self):
        return "I am " + self.name

class Faculty(Person):
    def introduce(self):
        return "I am Prof. " + self.name
```
