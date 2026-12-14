## Inheritance: "is a"

A student **is a** person, and a faculty member **is a** person. Write what they share once, in `Person`, and let the others inherit it.

```mermaid
graph TD
  P["Person: name, introduce()"] --> S["Student: + marks"]
  P --> F["Faculty: + department"]
```

`Student` and `Faculty` get everything `Person` has, and each adds its own extras.
