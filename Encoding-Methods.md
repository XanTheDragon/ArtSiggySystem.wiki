This goes over the encoding methods offered by the program.

# Method 1: ASCII
ASCII encoding is the default method. Every character you type in has a byte value associated with it (some have two, these are not supported). Similarly, RGB colors have 3 bytes associated with them. This method takes in what you type, converts the text into its number byte value, and sets the R, G, and B components of the pixel to that color. For instance, the text `Xan` becomes a pixel with `RGB[88, 97, 110]`. You can get this color back to text by copying the pixel(s) hex color codes and putting them into a hex translator. For instance, the word `Xan` conveniently perfectly maps into one pixel. Its hex color code is `58 61 6E`, which if you put that into a hex translator, comes out to be `Xan`

### Pros of ASCII:
* Relatively small signature size, three letters is one pixel.

### Cons of ASCII:
* Colors can be all over the place and erratic, making it difficult to hide. You can try to solve this by making random letters uppercase and lowercase. Uppercase letters are higher values.

***

# Method 2: Hex
This method is based on ASCII and works the same. The only difference is that before it turns your text into bytes, it turns your text into Hex first. In this specific case, it's a sort of "double encoding". This means that `Xan` is first translated into hex, `58616E`, and then every letter or number in that Hex is transformed into a pixel color. The text `Xan` spits out two pixels, the first with the color `RGB[53, 56, 54]` and the second with the color `RGB[49, 54, 69]`. To turn this method back into text, copy the hex code of the pixel(s) and put it into a hex translator. In this case, the pixels come out as: `35 38 36 31 36 45`. When you translate that, you'll get more hex out, which will be `58 61 6E` in this case. Translate it again, and you will get `Xan`

### Pros of Hex:
* Redundant encoding makes searching for signatures take a tiny bit longer if someone doesn't know what they're doing.

### Cons of Hex:
* Colors are very uniform and not diverse (15 possible values for R, 15 for G, and 15 for B) and it often comes out dark + close to grayscale most of the time.
* Twice the number of pixels that ASCII uses.

***

# Method 3: Base64
This method is identical to Hex, except instead of converting your text to Hex before turning it into raw bytes, it turns it into Base64, an alternate encoding method. See https://www.base64encode.org/ and/or https://www.base64decode.org/ for examples of this. The text `Xan` turns into `WGFu` which is then encoded into its raw bytes in the same way mentioned in the previous methods. `WGFu` comes out as two pixels, `RGB[87, 71, 70]` and `RGB[117, 0, 0]` (the G and B of the last one are 0 because they aren't used by any letters). The translation method is the same as Hex, where you start by translating the colors from hex `57 47 46 75` (remove the `00`s since those signify empty space) which will get you `WGFu` which you then will decode from Base64 using the website provided.

### Pros of Base64:
* Generally smaller than Hex
* Colors are fairly diverse but are different than ASCII, so if colors don't work well in ASCII this may work as an alternative.

### Cons of Base64:
* Certain combos can leave a lot of empty space, resulting in zero values for a color, leaving odd red pixels at the end of a sequence.
* Takes more space than ASCII

***

# Method 4: LSB
LSB stands for "Least Significant Bit"