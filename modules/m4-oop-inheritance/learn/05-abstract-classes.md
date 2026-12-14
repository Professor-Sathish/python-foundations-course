## Abstract classes

An **abstract class** exists only to be inherited from, and forces every child to provide some methods:

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
```

`Shape()` can't be created, and neither can a child that forgets `area`.
