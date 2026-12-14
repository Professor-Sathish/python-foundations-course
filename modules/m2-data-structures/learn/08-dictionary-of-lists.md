## A dictionary of lists

A value can be a list, so each student can keep several marks:

```python trace
students = {"Asha": [80, 90], "Ravi": [70, 60]}
for name, marks in students.items():
    print(name, sum(marks) / len(marks))
```

Press **Visualize** to see each name pointing to its own list.
