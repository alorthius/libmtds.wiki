Implementation [here](https://github.com/alorthius/libmtds/blob/master/include/mtds/ms_queue.hpp)

## Overview
A Michael-Scott lock-free queue with support for blocking pops.
Usable with any number of producers and consumers.

The queue is implemented as a singly linked list, with pointers to the head and tail. The **dummy node** technique manages both of them without double CAS.

## Dummy node
The queue is never empty (head and tail are never checked for being ```nullptr```). To provide physical (but not logical) nonemptiness, a dummy node is added in the constructor of the queue, which is both head and tail. Consequently, during ```dequeue```, the returned element becomes the new dummy node (new head), and the preceding dummy node (old head) gets deleted.

![image](https://user-images.githubusercontent.com/73172589/187084970-2e23f151-0f2b-495c-9558-77cc18396b9a.png)

## Helping
Another technique that is often used in lock-free programming is **helping**. After ```enqueue```, we only try once to update the tail in CAS, which may fail. If this is the case, the tail is actually updated in another method that can be called from another thread. The next ```enqueue``` checks whether the tail points to the last node, and tries to swing the tail to the last node if it lags behind. The same holds for next ```dequeue```: before doing its task, it checks tail for consistency and tries to move it to the next node if this is needed. In this way, the algorithm of a single operation is spread across all container's operations. In other words, one operation depends on others to finish its job (possibly, in another thread). 

## ABA problem

## Tagged pointers
Tagged pointers are used to deal with the ABA problem.

## Memory orders
Enumerator `std::memory_order` is used for setting the rules for memory access to be ordered around atomic operations. For every read or write operation, it is required to choose strict enough and not too slow ordering.



## Related sources:
* *Intro to the lock-free programming*: https://habr.com/ru/company/wunderfund/blog/322094/
* *Concurrent Queue Algorithms*: https://www.cs.rochester.edu/~scott/papers/1996_PODC_queues.pdf  
* *Safe Memory Reclamation* (tagged pointers, hazard pointers, etc.): https://habr.com/en/post/202190/  
* *Lock-free queues*: https://habr.com/en/post/219201/ 
* *Memory ordering*:
    * https://en.cppreference.com/w/cpp/atomic/memory_order 
    * https://habr.com/ru/post/197520/
    * https://preshing.com/20120913/acquire-and-release-semantics/

### Other implementations:
* *Libcdc*:  
    * Source code: https://github.com/khizmax/libcds  
    * Doc: http://libcds.sourceforge.net/doc/cds-api/index.html  
    * Intro guide: https://habr.com/ru/post/196834/
* *Boost*:
    * Source code: https://www.boost.org/doc/libs/1_54_0/boost/lockfree/queue.hpp