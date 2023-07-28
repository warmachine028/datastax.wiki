This page tells how to navigate through Arrays package of dataStax library.

## What are Arrays?
- Arrays are collection of similar items in **sequential order**.
- Arrays have **fixed sizes**, i.e. arrays are **static data Structures**.
- Arrays provide **indexing mechanism** for retrieval of items in **constant O(1) time**.
  - This is done by using pointer arithmetic internally.
  - Suppose if we know the properties like: _starting memory address_ and _size of item_
  - To retrieve the nth item: we can use the formula: starting_address + n * size_of_item

## Modules in Arrays:
1. [**Queue**](https://github.com/warmachine028/datastax/wiki/Queue)
- [Stack](https://github.com/warmachine028/datastax/blob/main/datastax/Arrays/Stack.py)
[PriorityQueue](https://github.com/warmachine028/datastax/blob/main/datastax/Arrays/PriorityQueue.py)
- 

