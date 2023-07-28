## Introduction
- A queue is a linear collection of items which follows [FIFO](https://en.wikipedia.org/wiki/FIFO) principle
- In this module a queue is implemented using a python List

### 1.1 Method signatures and Class Hierarchy
```python
class Queue(AbstractQueue):
    def __init__(self, *, capacity: Optional[int] = ...) -> None: ...
    def is_full(self) -> bool: ...
    def is_empty(self) -> bool: ...
    def enqueue(self, item: Any) -> int: ...
    def dequeue(self) -> Any: ...
    def __len__(self) -> int: ...
    def peek(self) -> Any: ...
```

### 1.2 Constructor
- Takes optional capacity as a keyword Argument
- If not passed, the queue has [_maxsize_](https://docs.python.org/3/library/sys.html) capacity
```python
Queue(10) # ❌ TypeError: Queue takes 1 positional argument but 2 were given
Queue(capacity=10) # ✅
```

### 1.3 _is_full_
- Takes no arguments
- This method returns whether a queue's List has length equal to the capacity.
```python
Queue(capacity=0).is_full() # True
Queue(capacity=10).is_full() # False
```

### 1.4 _is_empty_
- Takes no arguments
- This method returns whether a queue's List has length equal to 0.
```python
Queue(capacity=0).is_empty() # True
Queue(capacity=10).is_empty() # True
```

### 1.5 _enqueue_
- Takes an argument of any type
- Returns 0 on successful enqueue operation.
- Raises OverFlowError if queue is full
```python
Queue().enqueue(10) # ✅ 0
Queue(capacity=0).enqueue(10) # ❌ OverFlowError: Queue is already full, can't perform ENQUEUE ...
```

