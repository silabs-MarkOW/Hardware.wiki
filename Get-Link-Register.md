<pre>
        register uint32_t LR;
        __asm volatile ("MOV %0, LR\n" : "=r" (LR));
</pre>
[ref](https://community.silabs.com/s/article/how-to-read-the-link-register-lr-for-an-arm-cortex-m-series-device?language=en_US)