[Arm Exception](http://www.ethernut.de/de/documents/arm-exceptions.html)

While searching for the Page-Fault handler within the HAL for 32 bit arm, didn't find any page fault handler.

but:

- ARM Data Abort
- ARM Prefetch Abort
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

