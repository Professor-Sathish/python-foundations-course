## Sets

A **set** keeps each item only once, in no fixed order:

```python
present = {"Asha", "Ravi"}
present.add("Asha")        # already there: nothing changes
print(len(present))        # 2
print("Ravi" in present)   # True
```

`set([1, 2, 2, 3])` removes duplicates and gives `{1, 2, 3}`.
