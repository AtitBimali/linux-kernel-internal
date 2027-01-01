# Linux Boot Process

As soon as your computer powers on, the CPU gets the required voltage from motherboard. Then it starts executing instructions from a predefined starting address called the _**reset vetcor**_. The reset vector is a memory address that maps to the BIOS/UEFI firmware stored in the motherboard's flash memory. For example, in a x86 PC the CPU's reset vector is `0xFFFFFFF0`.
