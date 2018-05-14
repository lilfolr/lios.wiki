# Booting
## The very beginning
- The EIP register is hard-coded to `0xFFFFFFF0` - hence the first instruction executed must be here (named reset vector)
    - The BIOS will copy itself to RAM 
    - `0xFFFFFFF0` will generally a jump instruction to the BIOS section in memory.

## BIOS
- The BIOS searches for bootable devices
    - A device is _bootable_ if bytes 511 and 512 in the first sector are `0xAA55`
- If a bootable device is found the BIOS copies the first sector into RAM starting at `0x7c00`
    - It then executes this code, named the **bootloader**

## Bootloader
- The bootloader loads the kernel at address `0x100000`.
- bootloaders run in 16-bit mode -> named **real mode**
    - The GRUB bootloader switches to the 32-bit **protected mode**

## GRUB
- Grub requires the kernel to be compiled with the multiboot spec
    - The spec requires:
        - The kernel contain a header within the first 8 KiloBytes
        - The header must contain 3, 4 byte fields:
            - a **magic** field containing `0x1BADB002`
            - a **flags** field -> set to `0`
            - a **checksum** field set such that:
                - magic + flags + checksum = 0