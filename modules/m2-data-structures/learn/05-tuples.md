## Tuples

A **tuple** is like a list that can't change. Use round brackets:

```python
point = (3, 4)
print(point[0])   # 3
x, y = point      # unpacking: x is 3, y is 4
```

`point[0] = 5` is an error. Use a tuple for values that should stay fixed, and a list when you need to change items.
