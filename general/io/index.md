# IO

## Video
- Video memory in protected mode starts at `0xb8000`
- Supports 25 lines, each containing 80 ASCII characters
- Each character is 2 bytes
    - 1st byte = ASCII character
    - 2nd byte = _attribute-byte_
        - 1st 4 bits = foreground
        - 2nd 4 bits = background
        - EG: 0x02 = Black background; green foreground
### Attribute-byte Table

| Value | Color         |
| ----- | ------------- |
| 0     | Black         |
| 1     | Blue          |
| 2     | Green         |
| 3     | Cyan          |
| 4     | Red           |
| 5     | Magenta       |
| 6     | Brown         |
| 7     | Light Grey    |
| 8     | Dark Grey     |
| 9     | Light Blue    |
| a     | Light Green   |
| b     | Light Cyan    |
| c     | Light Red     |
| d     | Light Magenta |
| e     | Light Brown   |
| f     | White         |

## Port maps

### Keyboard
- `0x60`: The data
- `0x64`: The status

