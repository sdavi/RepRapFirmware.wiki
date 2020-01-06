# Firmware

The smoothieware bootloader (preinstalled on most LPC1768/9 based boards), sits at the beginning of the flash and is the code responsible for flashing the firmware.bin file from the sd card. The LPC port of RepRapFirmware utilises the original bootloader. 

![FlashMemoryImg](https://github.com/sdavi/RepRapFirmware/wiki/images/Flash.png)

SoftwareResetData is written using IAP when a fault occurs (hard fault, out of memory etc) before the controller resets. This data can then be read after the reset by running M122 to help diagnose what triggered the fault. The last sector (32K) is used and IAP requires at least 256 bytes be written, so we get 128 SoftwareResetData slots available. RepRapFirmware uses wear leveling when writing the software reset data, so it will fill all the slots before the sector is erased. 

# Memory

There is 1 block of 32K RAM and 2 blocks of 16K AHB RAM available on the LPC1768/9 CPUs. The 2 AHB RAM blocks are contiguous and as such is treated as a single 32K block, but the main memory and AHB memory are not contiguous.  

Certain buffers need to be placed in AHB RAM, such as ethernet buffers to use DMA etc. Since the Ethernet buffers can be large, the linker script is written to place most of the other static memory as well into the AHB RAM.

![MemoryLayoutImg](https://github.com/sdavi/RepRapFirmware/wiki/images/Memory.png)

As the main and AHB memory locations are not contiguous, the LPC port of RepRapFirmware uses [FreeRTOS Heap5 Allocation](https://www.freertos.org/a00111.html#heap_5). Heap5 is allocated very early during initialisation and the "new" and "delete" operators are implemented in the LPC Core code to use pvPortMalloc and vPortFree. 

At least 256 bytes are left free at for the stack (used before the scheduler has started and for ISRs) and large enough to also hold the software reset data object. 


