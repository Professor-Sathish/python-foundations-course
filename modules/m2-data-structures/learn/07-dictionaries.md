## Dictionaries

A **dictionary** stores **key: value** pairs and looks things up by key:

```python
marks = {"Asha": 84, "Ravi": 72}
print(marks["Asha"])         # 84
marks["Meena"] = 91          # add a key
print(marks.get("John", 0))  # 0: John isn't there
```

`for name, mark in marks.items():` loops over every pair.
