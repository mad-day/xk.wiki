[Arm Exception](http://www.ethernut.de/de/documents/arm-exceptions.html)

While searching for the Page-Fault handler within the HAL for 32 bit arm, didn't find any page fault handler.

but:

- ARM Data Abort ("Data Access Memory Abort")
- ARM Prefetch Abort ("Instruction Fetch Memory Abort")
```
FUNCTION(arm_prefetch_abort)
    saveall_offset #4
    /* r0 now holds pointer to iframe */

    bl      arm_prefetch_abort_handler

    restoreall

FUNCTION(arm_data_abort)
    saveall_offset #8
    /* r0 now holds pointer to iframe */

    bl      arm_data_abort_handler

    restoreall
```

These *Memory Aborts* can have different causes such as "alignment fault", "translation fault", "access flag fault", "domain fault", "permission fault", "debug event", "synchronous external abort", "asynchronous external abort", etc...

The "translation fault" is especially interesting, since that is a Page Fault (i think).