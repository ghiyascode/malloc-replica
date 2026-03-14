# Malloc Replica

This is a custom `malloc` and `free`.

## Building and Running the Code

The code compiles into four shared libraries and six test programs. To build the code, change to your top level directory and type:
```
make
```
Once the library is built, it could be used to override the existing `malloc` by setting `LD_PRELOAD`. The following example shows running the `ffnf` test using the First Fit shared library:
```
$ env LD_PRELOAD=lib/libmalloc-ff.so tests/ffnf
```

To run the other heap management schemes replace libmalloc-ff.so with the appropriate library:
```
Best-Fit: libmalloc-bf.so
First-Fit: libmalloc-ff.so
Next-Fit: libmalloc-nf.so
Worst-Fit: libmalloc-wf.so
```
## Program Functionality

1. Implemented splitting and coalescing of free blocks. If two free blocks were adjacent they were combined. If a free block was larger than the requested size it was split into two.
2. Implemented three additional heap management strategies: Next Fit, Worst Fit, Best Fit (First Fit was already implemented).
3. Added counters in the code for tracking the following events:

- Number of times the user called `malloc` successfully
- Number of times the user called `free` successfully
- Number of times an existing block was reused
- Number of times a new block was requested
- Number of times a block was split
- Number of times blocks were coalesced
- Number of blocks in the free list as the program exited
- Total amount of memory requested
- Maximum size of the heap

The code prints the statistics ( **THESE STATS ARE FAKE**) upon exit and looked similar to:
```
mallocs: 8
frees: 8
reuses: 1
grows: 5
splits: 1
coalesces: 1
blocks: 5
requested: 7298
max heap: 4096
```