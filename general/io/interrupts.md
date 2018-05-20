## The Process:

1.  Key is pressed
2.  Keyboard sends signal to PIC [interrupt controller] on interrupt line `IRQ1`
3.  **Interrupt Number** = PIC offset (from `ICW2`) + input line number (1, from `IRQ1`)
    1.  `0x20 + 1 = 0x21`
4.  **Interrupt Descriptor Table** matches the interrupt number to the address of its handler

## PICs

### Data layout

* PIC chops have **8** input lines: `PIC1` & `PIC2`.
  * `PIC1` Gets input from `IRQ0` to `IRQ7`
  * `PIC1` Uses `0x20` for command; and `0x21` for data
  * `PIC2` Gets input from `IRQ8` to `IRQ15`
  * `PIC2` Uses `0xA0` for command; and `0xA1` for data

### Setup

* In _protected mode_, PICs must be initialized with **Initialization command words (ICW)**:
  * Send `0x11` [**ICW1**]
  * Send its vector offset [**ICW2**]
    * This is the values we add the input line number to for the Interrupt number
  * Send how it's wired as master/slaves [**ICW3**]
    * How you would use cascading inputs to outputs. Not used yet
  * Send environment information [**ICW4**]
    * Set the lower bit to tell PICs we are running in 80x86 mode

## Interrupt Masks

* Each PIC has a 8bit **Interrupt Mask Register (IMR)**
* If a bit is set the PIC ignore the request
  * We can disable the nth IRQ line by making the nth bit in the **IMR** 1
* Reading from the data port returns the IMR register
* Writing to it sets the register
* Should be disabled if not used

## Interrupt Descriptor Table

* Each IDT entry is 64 bits
* The handler address is stored in 2 16bit parts
  * the lower bits are in the 1st 16bits
  * the higher bits are in the last 16 bits

| Name     | Bit    | Full Name                  | Description  |
| -------- | ------ | -------------------------- | ----------   |
| Offset   | 0..15  | offset 1                   | Lower part of the interrupt function's offset address |
| Selector | 16..31 | Selector                   | Selector of the interrupt function. See Selectors  |
| 0        | 32..39 | Zero                       | Must be 0  |
| Type     | 40..43 | Gate Type                  | See Gate  Types | 
| S        | 44     | Storage Segment            | Set to 0 for interrupt and trap gates |
| DPL      | 45,46  | Descriptor Privilege Level | Gate call protection. Specifies which privilege Level the calling Descriptor minimum should have. So hardware and CPU interrupts can be protected from being called out of userspace. |
| P        | 47     | Present                    | Set to 0 for unused interrupt |
| Offset   | 48..63 | offset 2                   | Higher part of the offset  |

### Gate Types

| 0b0101 | 0x5 | 5 | 80386 | 32 bit task gate |
| 0b0110 | 0x6 | 6 | 80286 | 16-bit interrupt gate |
| 0b0111 | 0x7 | 7 | 80286 | 16-bit trap gate |
| 0b1110 | 0xE | 14 | 80386 | 32-bit interrupt gate |
| 0b1111 | 0xF | 15 | 80386 | 32-bit trap gate |

### Selector
- Selectors are called the segment registers - CS, DS, ES, FS, GS - in protected mode, which are index registers holding an index pointer into a table (GDT, LDT), in other words holding indexes to a Descriptor.
- Bit brake-down
    - 0,1: Requested Privilege level. CPU checks these before any selector is changed.
    - 2: Table index. 0=GDT; 1=LDT
    - 3..15: Index to a descriptor table

`lidt` assembly command tells up where the IDT is
