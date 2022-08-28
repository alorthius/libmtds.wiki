A Michael-Scott lock-free queue with support for blocking pops.
Usable with any number of producers and consumers.

The queue is implemented as a singly linked list, with pointers to the head and tail. The **dummy node** technique manages both of them without double CAS.

## Dummy node
The queue is never empty (head/tail are never checked for equality with ```nullptr```). To provide physical (but not logical) nonemptiness, a dummy node is added in the constructor of the queue, which is both head and tail. Consequently, during ```dequeue```, the element that is returned becomes the new dummy node (new head), and the preceding dummy node (old head) gets deleted.

## Helping
Another technique that is often used in lock-free programming is **helping**. After ```enqueue```, we only try once to update the tail in CAS, which may fail. If this is the case, the tail is actually updated in another method that can be called from another thread. The next ```dequeue``` checks whether the tail points to the last node, and tries to swing the tail to the last node if it lags behind.

![image](https://user-images.githubusercontent.com/73172589/187084970-2e23f151-0f2b-495c-9558-77cc18396b9a.png)

Tagged pointers are used to deal with the ABA problem.
