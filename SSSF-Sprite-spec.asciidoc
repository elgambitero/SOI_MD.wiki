Sprite frames are stored in a propietary format that had to be read byte by byte and interpreted. This is the theory on it's structure so far:

+ 4 bytes with the amount of colors in the palette. (from now on, COLORS)
+ 8 bytes of padding, with 00s.
+ COLORS bytes, with the colors in sets of 4bytes, 00 BB GG RR.
+ 4 bytes, suspected to be 2 bytes for sprite height and sprite width. (from now on, XX and YY)
+ 8 bytes of padding
+ Blocks of XX by YY bytes, with the frames.
