How to build and flash release edgetx release firmware

```
rm -rf arm-none-eabi  arm-none-eabi-prefix  CMakeCache.txt  CMakeFiles  cmake_install.cmake  Makefile  native  native-prefix
cmake -DPCB=M207 -DPCBREV=MODAL_ZORRO -DDEFAULT_MODE=2 -DINTERNAL_MODULE_MULTI=NO -DMULTIMODULE=NO -DGHOST=NO -DDEBUG_SEGGER_RTT=n -DDEBUG=n -DCMAKE_BUILD_TYPE=RELEASE ../
make arm-none-eabi-configure
make -j`nproc` firmware
```

To push firmware with st-link
```
st-flash write ./arm-none-eabi/firmware.bin 0x08000000
```

Warning!:
Updating with USB required Release binary, debug binary will brick if flashing over USB