How to build and flash release edgetx release firmeware

```
cmake -DPCB=M207 -DPCBREV=MODAL_ZORRO -DDEFAULT_MODE=2 -DGVARS=YES -DDEBUG_SEGGER_RTT=n -DDEBUG=n -DCMAKE_BUILD_TYPE=RELEASE ../
make arm-none-eabi-configure
make -j`nproc` firmware
```

Warning!:
Updating with USB required Release binary, debug binary will brick if flashing over USB