# OOP II: inheritance

A college has students and faculty. Both have a name and an email address, and both can introduce themselves, but a student also has marks and a faculty member has a department. Writing the shared parts twice would mean fixing every mistake twice. **Inheritance** lets one class reuse and extend another.

## The idea: "is a"

A student **is a** person. A faculty member **is a** person. So we write the shared parts once, in a `Person` class, and let `Student` and `Faculty` **inherit** from it.

```mermaid
graph TD
  P["Person: name, email, introduce()"] --> S["Student: + marks"]
  P --> F["Faculty: + department"]
```

The arrows point from the general class to the more specific ones: `Student` and `Faculty` get everything `Person` has, and each adds its own extras.

- `Person` is the **parent** class (also called the base class or superclass).
- `Student` and `Faculty` are **child** classes (subclasses).

## Writing a child class

Put the parent class in brackets after the child's name:

```python
class Person:
    def __init__(self, name, email):
        self.name = name
        self.email = email

    def introduce(self):
        return f"Hi, I am {self.name}"

class Student(Person):
    pass                     # nothing new yet

s = Student("Asha", "asha@example.org")
print(s.introduce())         # Hi, I am Asha
```

`Student` did not define `__init__` or `introduce`, but it **inherited** both from `Person`.

## Adding data with `super()`

When a child class needs extra data, it defines its own `__init__`. It should still let the parent set up the shared attributes, by calling the parent's `__init__` through `super()`:

```python
class Student(Person):
    def __init__(self, name, email, marks):
        super().__init__(name, email)   # parent sets name and email
        self.marks = marks              # child adds marks
```

:::callout{type="warning" title="Forgetting super().__init__"}
If the child's `__init__` does not call `super().__init__(...)`, the parent's setup never runs, and using `self.name` later gives an `AttributeError`.
:::

## Method overriding

A child class can **override** a parent's method by defining a method with the same name. The child's version is used for child objects:

```python
class Faculty(Person):
    def __init__(self, name, email, department):
        super().__init__(name, email)
        self.department = department

    def introduce(self):
        return f"Hi, I am {self.name} from {self.department}"
```

A child method can also build on the parent's version by calling it with `super()`:

```python
    def introduce(self):
        return super().introduce() + f" from {self.department}"
```

## Polymorphism

**Polymorphism** means "many forms": different classes answer the same method call in their own way. Code that calls `introduce()` does not need to know which kind of person it has:

```python trace
class Person:
    def __init__(self, name):
        self.name = name

    def introduce(self):
        return "I am " + self.name

class Faculty(Person):
    def introduce(self):
        return "I am Prof. " + self.name

people = [Person("Asha"), Faculty("Rao")]
for p in people:
    print(p.introduce())
```

Press **Visualize** and watch the loop: the same line `p.introduce()` runs `Person.introduce` for the first object and `Faculty.introduce` for the second.

You can check an object's class with `isinstance`: `isinstance(s, Person)` is `True` for a `Student`, because a student is a person.

## Going further

### Abstract classes with `abc`

Sometimes a parent class only exists to be inherited from, and every child **must** provide a certain method. An **abstract class** enforces that:

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Square(Shape):
    def __init__(self, side):
        self.side = side

    def area(self):
        return self.side * self.side

print(Square(3).area())   # 9
```

`Shape()` itself cannot be created: Python raises a `TypeError`. A child that forgets to define `area` cannot be created either. This catches mistakes early.

### Composition: "has a"

Inheritance models **is a**. When one thing **has** another, store it as an attribute instead. This is called **composition**:

```python
class Address:
    def __init__(self, city):
        self.city = city

class Student:
    def __init__(self, name, address):
        self.name = name
        self.address = address    # a Student HAS AN Address

s = Student("Asha", Address("Coimbatore"))
print(s.address.city)             # Coimbatore
```

A student is not a kind of address, so inheritance would be wrong here. A good rule: use inheritance for "is a", and composition for "has a".

:::callout{type="info" title="Summary"}
A child class inherits a parent's attributes and methods, adds its own with `super().__init__(...)`, and can override methods. Polymorphism lets one method call behave correctly for each class. Abstract classes force children to implement methods, and composition models "has a" relationships.
:::
