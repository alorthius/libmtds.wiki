Implementation [here](https://github.com/alorthius/libmtds/blob/master/include/mtds/details/backoff.hpp)

## Overview
Back-off strategies are used in both enqueue and dequeue operations to increase queue performance.

```
template<typename U> void enqueue(U&& value) {
    Backoff backoff;
    while ( true ) { 
    ... all the boring stuff ...
    ... CAS unsuccessful, the loop continues ...
    backoff(); 
    }
}
```
There are 2 strategies implemented as functors:

1. *Yield back-off*
There is a set lower bound for the number of unsuccessful CAS instructions. This back-off will be executed only if the number of unsuccessful CAS's reaches that bound and will not be executed otherwise. The yield strategy is to perform `std::this_thread::yield()`, which switches the execution onto other threads that modify the container structure and are the reasons for the unsuccessful CAS operations in the current thread.

2. *Exponential back-off*
After every unsuccessful CAS instruction, we perform a certain number of `nop` instructions, starting with a small initial value. With every unsuccessful CAS, that value increases exponentially on a given step until it reaches the upper bound.

## Related sources:
* *Libcdc* back-off implementation: https://github.com/khizmax/libcds/blob/master/cds/algo/backoff_strategy.h
* *Back-off strategies*: https://habr.com/ru/post/216013/