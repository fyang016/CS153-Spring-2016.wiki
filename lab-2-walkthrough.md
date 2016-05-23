Outline the implementation of the semaphore acquire function using pseudocode. Also present the pseudocode for problem 3 of the synchronization problems.



Reach chapter 2 in the xv6 book. Briefly explain the operation of kvmalloc() and mappages() and Figure 2-2.

kvmalloc():
kvmalloc() creates and swithces to a page table with the mappings above KERNBASE required for the kernel to run.


mappages():
mappages installs mappings into a page table for a range of virtual addresses to a corresponding range of physical addresses.


Operation of Figure 2-2:

Before entering the trapframe, the processor saves user mode registers (if applicable). Then, when the trap code is done, the processor restores the user mode processor register when the kernel returns to the current process, so that the processor can continue exactly as it was when the trap started.

Outline your plan to implement Part 2.1

As of now, xv6 puts code into page 0

if you dereference a null pointer when you have code in page 0, you won't get an error

SO, you have to free the space of page 0 (make page 0 invalid) by moving the code out of it (e.g. shifting everything up one page) and then it is simply a matter of changing error messages