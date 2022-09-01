Implementation [here](https://github.com/alorthius/libmtds/blob/master/include/mtds/treiber_stack.hpp)

## Overview
- A Treiber lock-free stack with support for blocking pops.
- Usable with any number of producers and consumers.
- The stack is implemented as a singly linked list with a pointer to the head.
- Uses tagged pointers to avoid the ABA problem.

## Related sources:
* *Treiber stack*: https://habr.com/ru/post/216013/