# Python basics: the five building blocks

Welcome! This module assumes you have never written a program before. By the end you will know the five ideas that almost every Python program is built from:

1. **Variables and data types:** giving names to values.
2. **Output and input:** showing results and asking the user for data.
3. **Conditionals:** making decisions with `if`, `elif` and `else`.
4. **Loops:** repeating work with `for` and `while`.
5. **Functions:** packaging steps under a name so you can reuse them.

Each idea comes with one short example. Read the example, then try changing it in the practice activities.

:::callout{type="tip" title="How to practise"}
In every coding activity there is a **Run** button that runs your code and shows the output, and a **Run tests** button that checks your answer. Running code never costs you anything, so experiment freely.
:::

## 1. Variables and data types

A **variable** is a name that refers to a value. You create one with `=`, which means "store this value under this name". It does not mean "is equal to" like in maths.

```python
name = "Asha"
age = 19
height = 1.62
is_student = True
```

Every value has a **data type**. These four are the ones you will use most:

| Type | Meaning | Examples |
|---|---|---|
| `int` | whole numbers | `19`, `-3`, `0` |
| `float` | numbers with a decimal point | `1.62`, `3.0` |
| `str` | text (a "string" of characters) | `"Asha"`, `'hello'` |
| `bool` | true or false | `True`, `False` |

You can ask Python for the type of any value with `type()`:

```python
print(type(19))      # <class 'int'>
print(type("19"))    # <class 'str'>
```

Notice that `19` and `"19"` are different: the quotes make it text.

**Naming rules:** a variable name can contain letters, digits and underscores, but it cannot start with a digit and cannot contain spaces. `total_marks` is fine; `total marks` and `1st_mark` are not. Python is case-sensitive, so `Total` and `total` are two different names.

## 2. Output and input

### Output with `print`

`print()` shows values on the screen. You can print several values separated by commas, and Python puts a space between them:

```python
name = "Asha"
print("Hello,", name)    # Hello, Asha
```

An **f-string** lets you place variables inside text. Put `f` before the quotes and the variable in curly braces:

```python
marks = 87
print(f"{name} scored {marks} marks")    # Asha scored 87 marks
```

You can also control how many decimal places a number shows: `f"{3.14159:.2f}"` gives `3.14`.

### Input with `input`

`input()` waits for the user to type something and press Enter. It **always gives you a string**, even if the user types a number. To do arithmetic, convert it with `int()` or `float()`:

```python
text = input("Enter your age: ")
age = int(text)
print("Next year you will be", age + 1)
```

:::callout{type="warning" title="A very common mistake"}
`input("Enter a number: ") + 1` causes an error, because you cannot add a number to text. Convert first: `int(input("Enter a number: ")) + 1`.
:::

## 3. Conditionals: making decisions

A conditional runs some code only when a condition is true. Conditions use **comparison operators**:

| Operator | Meaning |
|---|---|
| `==` | equal to |
| `!=` | not equal to |
| `<` `>` | less than, greater than |
| `<=` `>=` | less than or equal, greater than or equal |

```python
marks = 72
if marks >= 90:
    print("Excellent")
elif marks >= 40:
    print("Pass")
else:
    print("Try again")
```

Python checks the conditions from top to bottom and runs **only the first block whose condition is true**. Here `72 >= 90` is false, `72 >= 40` is true, so it prints `Pass` and skips the rest.

```mermaid
graph TD
  A["marks = 72"] --> B{"marks >= 90?"}
  B -->|Yes| C["print Excellent"]
  B -->|No| D{"marks >= 40?"}
  D -->|Yes| E["print Pass"]
  D -->|No| F["print Try again"]
```

The flowchart shows the same decision: each diamond is one condition, checked in order, and only one of the three messages is printed.

:::callout{type="important" title="Indentation matters"}
The lines inside an `if`, `elif` or `else` must be indented (moved right, usually by 4 spaces), and the line before them must end with a colon `:`. Python uses indentation to know which lines belong to which block.
:::

You can combine conditions with `and`, `or` and `not`: `if marks >= 40 and attendance >= 75:`.

## 4. Loops: repeating work

### `for` loops

A `for` loop repeats once for each item in a sequence. `range(5)` produces the numbers 0, 1, 2, 3 and 4:

```python
for i in range(5):
    print("Round", i)
```

`range(1, 6)` starts at 1 and stops **before** 6, so it gives 1 to 5.

A very common pattern is to build up a total:

```python trace
total = 0
for mark in [70, 85, 90]:
    total = total + mark
print(total)
```

Press **Visualize** above to step through it and watch `total` grow: 0, then 70, then 155, then 245.

### `while` loops

A `while` loop repeats **as long as** its condition is true. Use it when you do not know in advance how many times to repeat:

```python
count = 3
while count > 0:
    print(count)
    count = count - 1
print("Go!")
```

This prints 3, 2, 1 and then `Go!`. If you forget to change `count`, the condition stays true forever. That is called an **infinite loop**; in KGPractica it is stopped automatically after 30 seconds.

## 5. Functions: naming a piece of work

A **function** is a named block of code that you can run whenever you need it. You **define** it with `def`, give it **parameters** (inputs) in brackets, and send a result back with `return`:

```python
def average(a, b):
    return (a + b) / 2

result = average(80, 90)
print(result)    # 85.0
```

When Python reaches `average(80, 90)`, it runs the function with `a = 80` and `b = 90`, and the `return` value replaces the call. A function that has no `return` gives back the special value `None`.

Functions make programs easier to read and test: you can check `average` on its own before using it in a bigger program.

## Putting it together: a grade calculator

The practice project asks you to combine all five ideas:

- **input** to read five subject marks,
- a **loop** to read and add them up,
- a **function** that turns an average into a letter grade,
- **if / elif / else** inside that function,
- **variables** to hold the total and the average.

Here is the shape of the program, with the details left for you:

```python
def grade(average):
    # use if / elif / else to return "A", "B", "C", "D" or "F"
    ...

total = 0
for subject in range(5):
    mark = int(input())
    total = total + mark

average = total / 5
print("Average:", average)
print("Grade:", grade(average))
```

## Going further

### `break` and `continue`

Inside a loop, `break` stops the loop immediately, and `continue` skips the rest of the current round and moves on to the next one:

```python
for n in range(1, 10):
    if n == 5:
        break        # stop the whole loop at 5
    if n % 2 == 0:
        continue     # skip even numbers
    print(n)
```

This prints 1 and 3. (`n % 2` is the remainder after dividing by 2, so it is 0 for even numbers.)

### Virtual environments and `pip`

KGPractica runs Python for you, inside the app. When you later install Python on your own computer, you will meet two tools:

- **`pip`** installs extra packages that other people have written, for example `pip install requests`.
- A **virtual environment** is a separate, private folder of packages for one project, so that projects do not interfere with each other. You create one with `python -m venv .venv` and then *activate* it before running `pip install`.

These commands are typed into your computer's terminal, not into a Python program, so you will not run them in this course. It is enough to know what they are for.

:::callout{type="info" title="Summary"}
Variables name values; `print` and `input` talk to the user; `if` makes decisions; `for` and `while` repeat; `def` creates reusable functions. Every program in the next modules uses these five ideas.
:::
