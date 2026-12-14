## Colons and indentation

The line that starts a block (`if`, `elif`, `else`, `for`, `while`, `def`) ends with a colon `:`. The lines inside the block are indented, usually by 4 spaces.

```python
if age >= 18:
    print("Adult")
```

Python uses the indentation to know which lines belong to the block. A missing colon or a missing indent is a `SyntaxError` or `IndentationError`.
