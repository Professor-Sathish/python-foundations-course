## Decisions with if, elif and else

```python
marks = 72
if marks >= 90:
    print("Excellent")
elif marks >= 40:
    print("Pass")
else:
    print("Try again")
```

Python checks each condition from the top and runs **only the first block that is true**. Here it prints `Pass`.

Compare with `==`, `!=`, `<`, `>`, `<=` and `>=`. Keywords are lowercase.
