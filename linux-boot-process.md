
# Linux Boot Process

As soon as your computer powers on, the CPU gets the required voltage from motherboard. Then it starts executing instructions from a predefined starting address called the _**reset vector**_. The reset vector is a memory address that maps to the BIOS/UEFI firmware stored in the motherboard's flash memory. For example, in a x86 PC the CPU's reset vector is `0xFFFFFFF0`. Since the reset vector is a small reserved location at the top of the initial address space, a typical firmware image may contain a short jump (`JMP`) instruction at that location. The CPU then jumps to the other location in the firmware where the actual initialization code begins.

The code/instruction perform a checklist called POST `(Power On Self Test)`. If everything works, the firmware identifies a bootable device or boot entry according to its configured boot order. It then loads the bootloader into memory and transfers control to it.

> How does the firmware know about the bootloader?
> 
> The firmware maintains boot configuration entries through **"Boot
> Variables"** stored in the non volatile firmware storage. It stores
> information like the bootloader's location, the system partition's
> location and the bootloader's executable path. We can use any
> bootloader we want as long as it is  compatible with the firmware's boot protocol.

The bootloader's job is to load the kernel from bootable device and initramfs `(initial RAM filesystem)` into memory. In Linux a tiny temporary filesystem is stored in RAM as initramfs . This is done to set up the hardware and their drivers properly. As soon as the process completes, the kernel reads the storage and mounts the root file system. From this point onward, the Linux kernel manages everything like CPU, Memory, Storage, Network etc.
