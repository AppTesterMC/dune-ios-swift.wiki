Copy protection is used between the prologue and the main game phase. It asks the user to check for an image in the manual and input the correct page number.
`PRT.HNM` provides 29 frames with thumbnails used in the manual.

58 first bytes of the file correspond to sizes for the 29 frames. Then each frame has the following format:
- 6-byte header containing the uncompressed and compressed frame size, and a salt value. The sum of the header bytes, truncated to 0xFF, must be equal to 0xAB (171)
- compressed buffer that must be decoded using RLE algorithm

The uncompressed buffer contains:
- 2 bytes of padding
- a palette definition with one or several 0xFF used as padding
- 4 bytes for width, height, flags and rendering mode
- the frame pixels