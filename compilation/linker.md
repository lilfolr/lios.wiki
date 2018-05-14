# Linking

## Commands

### `OUTPUT_FORMAT(elf32-i386)` 
 - Sets the output to be 32bit executable. 
 - ELF is for unix x86 architecture
### `ENTRY(start)`
- The symbol name that should be the entry of the executable (start)
### `SECTIONS`
- Define the layout of our executable
- The `.` character represents the **location counter**
    - Always initialized to `0x0` at the begining of the sections block
    - We start it at `0x100000` -> as thats where the kernel starts
- The `*` is a wildcard that matches any filename. 
    - The expression `*(.text)` means all .text input sections from all input files.


