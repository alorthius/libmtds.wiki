A Michael-Scott lock-free queue with support for blocking pops.
Usable with any number of producers and consumers.

The queue is implemented as a singly linked list, with pointers to the head and tail. The **dummy node** technique is used to manage both of them without double CAS.

## Dummy node
The queue is never empty (head/tail are never checked for equality with ```nullptr```). To provide physical (but not logical) nonemptiness, a dummy node is added in the constructor of the queue, which is both head and tail.

![image](https://user-images.githubusercontent.com/73172589/187084970-2e23f151-0f2b-495c-9558-77cc18396b9a.png)

Tagged pointers are used to deal with the ABA problem.
