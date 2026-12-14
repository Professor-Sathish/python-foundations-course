## Printing with f-strings

`print()` shows values. Separate several values with commas and Python puts a space between them.

An **f-string** puts values inside text. Write `f` before the quotes and each value in curly braces:

```python
name = "Asha"
marks = 87
print(f"{name} scored {marks}")   # Asha scored 87
```

The braces can hold a calculation too: `f"{7 + 8}"` gives `15`.
