# OOP I: classes and objects

So far you have stored a student's details in separate variables, or in a dictionary. As programs grow, it helps to keep a student's **data** (name, marks) together with the **actions** that use that data (work out the average, print a report). **Object-oriented programming (OOP)** does exactly that.

## Why classes?

Imagine tracking three students with plain variables:

```python
name1, marks1 = "Asha", [80, 90]
name2, marks2 = "Ravi", [70, 60]
name3, marks3 = "Meena", [95, 85]
```

Every new student needs new variable names, and any code that calculates an average has to be told which list belongs to whom. A **class** lets you describe what *every* student looks like once, and then create as many students as you need.

## Class versus object

- A **class** is a blueprint: it describes what data and behaviour something has.
- An **object** (also called an **instance**) is one real thing built from that blueprint.

```mermaid
graph LR
  C["class Student (blueprint)"] --> A["object: Asha"]
  C --> R["object: Ravi"]
  C --> M["object: Meena"]
```

One `Student` class produces three separate `Student` objects, each with its own name and marks.

Think of a house plan and the houses built from it: one plan, many houses, and each house can have its own paint colour.

## Writing a class: `__init__` and `self`

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks
```

- `class Student:` starts the blueprint. Class names start with a capital letter by convention.
- `__init__` (two underscores on each side) is a special method that runs **automatically when an object is created**. Its job is to set up the object's data.
- `self` is the object being created. `self.name = name` stores the `name` value **inside this object**.

You create objects by calling the class like a function. You do not pass `self`; Python does that for you:

```python
asha = Student("Asha", [80, 90])
ravi = Student("Ravi", [70, 60])
print(asha.name)      # Asha
print(ravi.marks)     # [70, 60]
```

## Attributes and methods

- **Attributes** are the data stored in an object: `asha.name`, `asha.marks`.
- **Methods** are functions defined inside the class. They always take `self` first, so they can use the object's attributes.

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def average(self):
        return sum(self.marks) / len(self.marks)

asha = Student("Asha", [80, 90])
print(asha.average())     # 85.0
```

When you write `asha.average()`, Python calls `average` with `self` set to `asha`.

```python trace
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def average(self):
        return sum(self.marks) / len(self.marks)

asha = Student("Asha", [80, 90])
ravi = Student("Ravi", [70, 60])
print(asha.average(), ravi.average())
```

Press **Visualize** to see two separate objects in memory, each with its own `name` and `marks`.

## Making objects printable: `__str__`

Printing an object normally shows something unhelpful like `<__main__.Student object at 0x...>`. Define `__str__` to choose what `print` shows. It must **return** a string:

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def __str__(self):
        return f"Student {self.name}"

print(Student("Asha", [80, 90]))     # Student Asha
```

## Creating objects from a list of records

Data often arrives as a list of records. A loop can turn each record into an object:

```python
records = [("Asha", [80, 90]), ("Ravi", [70, 60])]
students = []
for name, marks in records:
    students.append(Student(name, marks))

for s in students:
    print(s.name, s.average())
```

:::callout{type="warning" title="Forgetting self"}
Two mistakes cause most beginner errors here: leaving `self` out of a method's parameters (`def average():`), and writing `name` instead of `self.name` inside a method. Inside a class, the object's data is always reached through `self`.
:::

## Going further

### Class attributes

An attribute set on `self` belongs to **one** object. An attribute written directly inside the class belongs to the **class**, and is shared by all objects:

```python
class Student:
    school = "KG College"     # class attribute, shared
    count = 0

    def __init__(self, name):
        self.name = name      # instance attribute, one per object
        Student.count = Student.count + 1

a = Student("Asha")
b = Student("Ravi")
print(a.school, b.school)     # KG College KG College
print(Student.count)          # 2
```

### Properties

A **property** looks like an attribute but is calculated by a method each time you read it. Put `@property` above the method:

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    @property
    def average(self):
        return sum(self.marks) / len(self.marks)

asha = Student("Asha", [80, 90])
print(asha.average)       # 85.0  (no brackets)
asha.marks.append(100)
print(asha.average)       # 90.0  (always up to date)
```

:::callout{type="info" title="Summary"}
A class is a blueprint and an object is one thing built from it. `__init__` sets up a new object, `self` is the object itself, attributes hold data, methods hold behaviour, and `__str__` decides how the object prints.
:::
