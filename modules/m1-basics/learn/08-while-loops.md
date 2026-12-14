## Repeating with while

A `while` loop repeats **as long as** its condition is true. Use it when you don't know in advance how many rounds you need.

```python
count = 3
while count > 0:
    print(count)
    count = count - 1
```

The variable must exist before the loop checks it, and the loop must change it. Otherwise the condition stays true forever: an **infinite loop**.
