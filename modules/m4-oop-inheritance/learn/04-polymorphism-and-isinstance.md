## Polymorphism and isinstance

The same call can run different code for different classes:

```python
for p in [Person("Asha"), Faculty("Rao")]:
    print(p.introduce())
```

This is **polymorphism**. `isinstance(obj, Person)` asks whether an object is a `Person`. It is `True` for a `Faculty` too, because a faculty member is a person.
