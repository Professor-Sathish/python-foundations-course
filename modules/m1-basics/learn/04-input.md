## Reading input

`input()` waits for the user to type something and press Enter. It **always gives back a string**, even when the user types a number.

```python
age = int(input("Enter your age: "))
print("Next year you will be", age + 1)
```

:::callout{type="warning" title="Convert before you calculate"}
`input() + 1` is an error: you can't add a number to text. Use `int()` or `float()` first.
:::
