## Compare-And-Swap
*Compare-And-Swap (CAS)* is a basic read-modify-write (RMW) atomic operation. It means that it can't be divided - it is either done or not, and there is no intermediate execution state. It has the following pseudocode:
```
bool CAS( Node* addr, Node expected, Node new_val ) {
    if ( *addr == expected ) {
       *addr = new_val;
       return true;
    }
return false;
}
```
There are two implementations of that function in C++: `compare_exchange_strong` and `compare_exchange_weak`. The weaker version may result in spurious failures when the comparison fails even with the same content of the nodes.


## ABA problem
Consider the situation with 2 threads. The first thread *T1* reads the value of a node. Then, another thread *T2* interrupts the execution and pops that same node from the queue, deallocates and reallocates it, and pushes it back to the queue. Only after that, the execution switches again to the *T1*, and because the value of the node remains the same, the next Compare-And-Swap could succeed using the old pointer to the deallocated memory, even though the state has changed. This problem is known as an *ABA problem*.

## Tagged pointers
*Tagged pointers* are used to deal with the ABA problem. To remain the nodes unique, each of them stores a version *tag*. With each CAS instruction, the tag is being incremented by 1. Thus, in the previously described ABA problem, the nodes will be distinguished by the different tag values as different nodes, and the CAS will fail as expected.

To be able to use a *64-bit* CAS on the node, we can use the aligned and not used values of a 64-bit pointer to store the tag value. Thus, the first 12 and the last 2 bits of the pointer are used to store the tag, and the rest 50 bits are used for the memory address itself.

![image](https://user-images.githubusercontent.com/73172589/187549517-151b4a75-a942-45ba-8ae9-8186198c43d7.png)

Considering the fact that the maximal possible value of the tag is equal to (2^16 - 1) = 65535, there is a possibility for the tag to be overflowed. To deal with that, the tag is *cyclic*; it restores the version counter to 0 as soon as it reaches the upper limit.


## Memory orders
Enumerator `std::memory_order` is used for setting the rules for memory access to be ordered around atomic operations. For every read or write operation, it is required to choose strict enough and not too slow ordering.
