
## 1.1 Method signatures and Class Hierarchy
```python
class Node(AbstractNode):
    data: Incomplete
    def __init__(self, data: Any, _next: Optional[Self] = None) -> None: ...
    def set_next(self, _next: Optional[Self]): ...

```