## Looping over a list

`for` gives you each item in turn, so you can count or add as you go:

```python
count = 0
for mark in [35, 72, 90]:
    if mark >= 40:
        count = count + 1
print(count)   # 2
```

This "start at zero, add inside the loop" pattern is the one you'll use most.
