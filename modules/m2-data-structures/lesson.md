# Data structures in Python

In module 1 each variable held one value. Real programs work with **collections**: all the marks in a class, all the students in a section. Python has four built-in collections, called **data structures**:

| Structure | Looks like | Ordered? | Can change? | Duplicates? |
|---|---|---|---|---|
| `list` | `[70, 85, 85]` | yes | yes | allowed |
| `tuple` | `(10, 20)` | yes | no | allowed |
| `set` | `{"Asha", "Ravi"}` | no | yes | not allowed |
| `dict` | `{"Asha": 84}` | yes (by insertion) | yes | keys must be unique |

This module covers how to create each one, read from it, change it, loop over it, and choose between them.

## Lists

A **list** is an ordered collection in square brackets. It is the structure you will use most.

```python
marks = [70, 85, 90]
```

### Indexing

Each item has a position called an **index**, and indexes **start at 0**:

```python
print(marks[0])     # 70  (the first item)
print(marks[2])     # 90  (the third item)
print(marks[-1])    # 90  (negative indexes count from the end)
```

Asking for an index that does not exist, like `marks[3]`, gives an `IndexError`.

### Common list methods

```python
marks.append(65)     # add to the end      -> [70, 85, 90, 65]
marks.insert(0, 50)  # add at position 0   -> [50, 70, 85, 90, 65]
marks.remove(85)     # remove the value 85 -> [50, 70, 90, 65]
marks.sort()         # sort in place       -> [50, 65, 70, 90]
print(len(marks))    # 4, the number of items
print(sum(marks))    # 275
print(max(marks))    # 90
```

### Looping over a list

```python
for mark in marks:
    print(mark)
```

## Tuples

A **tuple** is like a list that cannot be changed after it is created. Use round brackets:

```python
point = (3, 4)
print(point[0])      # 3
```

Trying `point[0] = 5` gives an error. That is useful: a tuple protects values that should stay fixed, such as a date `(2026, 12, 14)` or a pair of coordinates.

You can **unpack** a tuple into separate variables:

```python
x, y = point
print(x, y)          # 3 4
```

## Sets

A **set** holds unique items, with no fixed order. Adding something that is already there does nothing:

```python
present = {"Asha", "Ravi"}
present.add("Meena")
present.add("Asha")          # already there: no change
print(len(present))          # 3
print("Ravi" in present)     # True, and very fast even for large sets
```

Sets are perfect for removing duplicates: `set([1, 2, 2, 3])` gives `{1, 2, 3}`.

## Dictionaries

A **dictionary** (`dict`) stores **key: value** pairs. You look things up by key instead of by position:

```python
marks = {"Asha": 84, "Ravi": 72}
print(marks["Asha"])         # 84
marks["Meena"] = 91          # add a new key
marks["Ravi"] = 75           # change an existing value
```

Asking for a key that does not exist, like `marks["John"]`, gives a `KeyError`. Use `get` to supply a default instead:

```python
print(marks.get("John", 0))  # 0
```

### Looping over a dictionary

```python
for name, mark in marks.items():
    print(name, mark)
```

`.keys()` gives just the keys and `.values()` just the values.

### Collections inside collections

Values can be any type, including lists. A dictionary of lists is a natural way to store several marks per student:

```python trace
students = {"Asha": [80, 90], "Ravi": [70, 60]}
for name, marks in students.items():
    average = sum(marks) / len(marks)
    print(name, average)
```

Press **Visualize** to see the dictionary in memory, with each name pointing to its own list of marks.

## Which one should I use?

```mermaid
graph TD
  A{"Look items up by a name or key?"} -->|Yes| D["dict"]
  A -->|No| B{"Need unique items only?"}
  B -->|Yes| S["set"]
  B -->|No| C{"Will the items change?"}
  C -->|Yes| L["list"]
  C -->|No| T["tuple"]
```

Read the chart from the top: a key-based lookup points to a dict, uniqueness points to a set, and otherwise choose a list if the items will change or a tuple if they will not.

## Going further

### Slicing

A **slice** takes part of a list (or string) with `[start:stop]`. Like `range`, it stops **before** `stop`:

```python
nums = [10, 20, 30, 40, 50]
print(nums[1:3])     # [20, 30]
print(nums[:2])      # [10, 20]   (from the start)
print(nums[3:])      # [40, 50]   (to the end)
print(nums[::-1])    # [50, 40, 30, 20, 10]  (reversed)
```

### Comprehensions

A **list comprehension** builds a new list from an old one in a single line:

```python
squares = [n * n for n in range(1, 6)]           # [1, 4, 9, 16, 25]
passed = [m for m in [35, 72, 90] if m >= 40]     # [72, 90]
```

Read it as "`n * n` for each `n` in the range". There are dictionary and set comprehensions too: `{name: len(name) for name in ["Asha", "Ravi"]}`.

### Strings are sequences too

A string behaves like a list of characters: you can index it, slice it and loop over it.

```python
word = "Python"
print(word[0])       # P
print(word[-1])      # n
print(word[0:3])     # Pyt
print(len(word))     # 6
```

Unlike lists, strings cannot be changed in place. Methods like `upper()`, `lower()`, `strip()` and `split()` return a **new** string:

```python
print("  hello ".strip().upper())   # HELLO
print("a,b,c".split(","))           # ['a', 'b', 'c']
```

:::callout{type="info" title="Summary"}
Lists are ordered and changeable; tuples are ordered and fixed; sets keep unique items; dictionaries map keys to values. Index from 0, slice with `[start:stop]`, and loop with `for`.
:::
