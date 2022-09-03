Welcome to the `libmtds` wiki!

## Table of content

### Getting started:
1. [Intro to the lock-free algorithms](https://github.com/alorthius/libmtds/wiki/Intro-to-Lock-Free)

### Containers:
1. [Single-lock queue](https://github.com/alorthius/libmtds/wiki/Single-Lock-Queue)
2. [Two-lock queue](https://github.com/alorthius/libmtds/wiki/Two-Lock-Queue)
3. [M&S queue](https://github.com/alorthius/libmtds/wiki/M&S-Queue)
4. [Treiber stack](https://github.com/alorthius/libmtds/wiki/Treiber-Stack)

### Tests:
1. [Tests](https://github.com/alorthius/libmtds/wiki/Tests)
2. [Benchmarks](https://github.com/alorthius/libmtds/wiki/Benchmarks)

## Extension ideas:
### Containers:
* [ ] Lock-free ordered-list
* [ ] Lock-free skip-list
* [x] Single-lock queue
* [x] Two-lock queue
* [x] M&S queue
* [ ] Bounded lock-free queue
* [ ] Lock-free priority queue
* [ ] Basket lock-free queue
* [x] Treiber stack
* [ ] Bounded lock-free stack
* [ ] Lock-free hash-map

### Memory reclamation:
* [x] Tagged pointers
* [ ] Hazard pointers
* [ ] Pass the Buck
* [ ] Epoch-based

## Tests:
* [ ] Better tests for the ABA problem
* [ ] Fix benchmarks testcase

## Related sources:
* *Lock-free queue and stack presentation*
    * Link (available via ucu domain): https://docs.google.com/presentation/d/1fm7U9CsRRkOpguCzBExag8tiIhrLXymqdQDEl7lcF6o/edit?usp=sharing
    * There were 2 presentations. The following link by default displays the final presentation, yet the midterm one can be found in the version history (it is marked there as a MIDTERM_PRESENTATION)

* All used materials and links are attached at the end of each page separately, depending on the topic