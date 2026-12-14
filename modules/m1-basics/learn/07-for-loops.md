## Repeating with for

A `for` loop runs once for each item. `range(1, 5)` gives 1, 2, 3 and 4: it stops **before** 5.

```python trace
total = 0
for n in range(1, 5):
    total = total + n
print(total)
```

Press **Visualize** to watch `total` grow one step at a time.
