Just some Notes

### Basic functionality.

* ~~TLB shootdown.~~ **DONE!**
    * ~~In `include/kernel/mp.h` add `MP_IPI_INVALIDATE_TLB` to `mp_ipi_t`.~~ **DONE!**
    * ~~Add a function for this task, like `void mp_invalidate_tlb(void);`.~~ **DONE!**
* Extend the thread data structure in `include/kernel/thread.h` for User Process control.
    * Add a new field like 'void *user_data;'
    * ,or build a structure enclosing `thread_t`

### Potential design and/or scalability flaws

* `typedef uint32_t mp_cpu_mask_t;` in `include/kernel/mp.h` (what is about machines with more than 64 cores?)
