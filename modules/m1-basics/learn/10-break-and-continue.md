## break and continue

Inside a loop, `break` stops the whole loop, and `continue` skips to the next round.

```python
for n in range(1, 10):
    if n == 5:
        break        # stop at 5
    if n % 2 == 0:
        continue     # skip even numbers
    print(n)
```

This prints 1 and 3. `n % 2` is the remainder after dividing by 2.
