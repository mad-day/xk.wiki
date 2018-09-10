Just some Notes

### Basic functionality.

* TLB shootdown.
    * In `include/kernel/mp.h` add `MP_IPI_INVALIDATE_TLB` to `mp_ipi_t`.

### Potential design and/or scalability flaws

* `typedef uint32_t mp_cpu_mask_t;` in `include/kernel/mp.h` (what is about machines with more than 64 cores?)
