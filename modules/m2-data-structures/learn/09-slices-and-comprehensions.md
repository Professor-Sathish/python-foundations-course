## Slices and comprehensions

A **slice** `[start:stop]` takes part of a list, stopping **before** `stop`:

```python
nums = [10, 20, 30, 40, 50]
print(nums[1:3])    # [20, 30]
print(nums[::-1])   # reversed
```

A **comprehension** builds a new list in one line:

```python
passed = [m for m in [35, 72, 90] if m >= 40]   # [72, 90]
```
