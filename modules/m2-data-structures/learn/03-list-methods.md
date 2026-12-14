## Changing a list

```python
marks = [70, 85]
marks.append(65)     # add to the end   -> [70, 85, 65]
marks.insert(0, 50)  # add at index 0   -> [50, 70, 85, 65]
marks.remove(85)     # remove a value   -> [50, 70, 65]
marks.sort()         # sort in place    -> [50, 65, 70]
```

`len(marks)` counts the items, and `sum`, `max` and `min` work on lists of numbers.
