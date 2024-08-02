Worm call animation relies on two sprite files : 
- `SHAI.HSQ` contains 45 images and the color palette
- `SHAI2.HSQ` contains 17 additional images

Like all animations, definition can be found at the end of `SHAI.HSQ`. However, its format differs from characters, due to the size of the sprites used and how the animations must move across the screen.

Therefore, all coordinates are relative to the screen, and all components are expressed as an unsigned 16-bit integer (Long Endian).

Frames are separated with a rectangle definition, defined by two coordinates for top-left and bottom-right of the region. Most plausible explanation is a rendering optimization where a framebuffer keeps a version with the sky and empty desert, and performs a blit operation to cover the previous sprite and avoid redrawing all the screen.

Algorithm : 
```
Read 2 UInt16 LE = must be 0x0000 (animation header)
Read 2 UInt16 LE = must be 0x033A (total bytes for animation)
MAX_SPRITE_INDEX = 0

WHILE !EOF()
    PEEK  4 Uint16 LE = X1, Y1, X2, Y2
    
    IF X1 < Y1 AND X2 < Y2 AND X1 != MAX_SPRITE_INDEX + 1
       Clear the region with the rectangle coordinates
       SEEK file to 8 bytes further
       CONTINUE
    ENDIF

    READ 3 UInt16 LE = X, Y, SPRITE_INDEX
    Draw the sprite at the index with the coordinates
    MAX_SPRITE_INDEX = SPRITE_INDEX
ENDWHILE
```

Comparing using the rectangle approach *almost* works, but the sprite at index 51 has a set of coordinates that are mistakenly interpreted as a rectangle. 
As most of the animation follows the sprite order in the HSQ files, my hack was to set a `MAX_SPRITE_INDEX` variable to ensure sprites and rectangles are correctly differentiated.