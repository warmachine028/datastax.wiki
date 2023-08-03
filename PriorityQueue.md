## Introduction
- A [priority queue](https://en.wikipedia.org/wiki/Priority_queue) is a strict queue follows [FIFO](https://en.wikipedia.org/wiki/LIFO) principle with priority incorporated within its items.
- Provides basic functionalities all basic functionalities of queue with special restrictions.


### Usage
```python
from datastax.Arrays import PriorityQueue
```

### 1.1 Method signatures and Class Hierarchy
```python
class PriorityQueue(Queue):
    comparator: Callable
    def __init__(self, *, capacity: Optional[int] = ..., custom_comparator: Optional[Callable] = ...) -> None: ...
    def swap(self, index1: int, index2: int) -> None: ...
    def heapify(self, index: int, length: int) -> None: ...
    def dequeue(self) -> Any: ...
    def enqueue(self, item: Any) -> int: ...

```

### 1.2 Constructor
- Takes 2 optional keyword Arguments
  - capacity: [_maxsize_](https://docs.python.org/3/library/sys.html)(default)
  - custom_comparator: [_max_](https://docs.python.org/3/library/functions.html)(default)
```python
PriorityQueue(10) # ❌ TypeError: Stack takes 1 positional argument but 2 were given
PriorityQueue(lambda a, b: a) # ❌ TypeError: Stack takes 1 positional argument but 2 were given
PriorityQueue() # ✅
PriorityQueue(capacity=10) # ✅
PriorityQueue(custom_comparator=lambda car1, car2: car1 if car1.topSpeed > car2.topSpeed else car2) # ✅
PriorityQueue(capacity=5, custom_comparator=lambda c1, c2: c1 if c1.age > c2.age else c2) # ✅
```

### 1.3 _is_full_
- Takes no arguments.
- Returns True if stack is full.
```python
Stack(capacity=0).is_full() # True
Stack(capacity=10).is_full() # False
```

### 1.4 _is_empty_
- Takes no arguments.
- Returns True if stack is empty.
```python
Stack(capacity=0).is_empty() # True
Stack(capacity=10).is_empty() # True
```

### 1.5 _push_
- Takes 1 argument of any type and inserts it in the end of the stack.
- Returns 0 on successful push operation.
- Raises `OverflowError` if stack is found full.
```python
Stack().push(10) # 0 ✅
Stack(capacity=0).push(10) # ❌ OverflowError: Stack is already full, can't perform PUSH ...
```

### 1.6 _pop_
- Takes no arguments and removes 1 item from the top of the stack.
- Returns the item of successful pop operation.
- Raises `UnderflowError` if stack is found empty.
```python
s = Stack() 
s.push(10) 
s.pop() # 10 ✅
s.pop() # ❌ UnderflowError: Stack is already empty, can't perform POP ...

```

### 1.7 _peek_
- Takes no arguments and returns the item from the top of the stack.
- returns `STACK EMPTY` if stack is found empty
```python
s = Stack() 
s.push(10)
s.peek() # 10 

---

s.pop()
s.peek() # 'STACK EMPTY'
```