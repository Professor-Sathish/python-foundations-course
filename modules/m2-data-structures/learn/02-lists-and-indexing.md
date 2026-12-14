## Lists and indexing

A list keeps items in order. Each item has an **index**, and indexes start at **0**:

```python
marks = [70, 85, 90]
print(marks[0])    # 70, the first item
print(marks[-1])   # 90, counting from the end
```

`marks[3]` is an `IndexError`: a list of three items has indexes 0, 1 and 2.
