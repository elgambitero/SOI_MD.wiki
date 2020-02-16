Sprite frames are stored in a propietary format that had to be read byte by byte and interpreted. This is the theory on it's structure so far:

Please note that everything is stored in big endian because of PowerPC

## File header

The file header is just a frame offset table.

+ 4 bytes with the amount of frames in the file. (from now on, FRAMES).
+ 8 bytes of padding, with 00s.
+ 4 * FRAMES bytes, with the offsets of the frames.

And after that, the frames, which have a header as well.

## Frame header

it is composed following this scheme.

+ 2 bytes containing the sprite width.
+ 2 bytes containing the sprite height.
+ 4 bytes of padding, with 00s.
+ 4 bytes, with the lenght of this frame's header. (FR_HEADER_LENGTH)
+ Random number of bytes, a list of pixel skips.
    + the first amount of pixels in the buffer are rendered transparent, the second amount is painted with pixels from the pixel buffer, the third amount is render transparent, and so on. The sum of these bytes is expected to match the number of pixel when you reach the last byte.
+ 9 bytes, with misterious data

And then, the pixel info, on palette indexes, said palette is on another file. (clut resource)

The misterious bytes are suspected to contain information on the mask referring to transparent pixels. The lenght of the arrays pixels does not match widthXheight. The array does not seem to contain transparent pixels.
