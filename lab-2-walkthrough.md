Outline the implementation of the semaphore acquire function using pseudocode. Also present the pseudocode for problem 3 of the synchronization problems.



Reach chapter 2 in the xv6 book. Briefly explain the operation of kvmalloc() and mappages() and Figure 2-2.

kvmalloc():
kvmalloc() creates and swithces to a page table with the mappings above KERNBASE required for the kernel to run.


mappages():
mappages installs mappings into a page table for a range of virtual addresses to a corresponding range of physical addresses.


Figure 2-2:



Outline your plan to implement Part 2.1