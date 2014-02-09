These are steps on how to include non-spacing and non-marking glyphs using FontLab Studio v5.1.3, Mac.

### 1) Open `.vfb`:

Assuming you already have your icon/logo setup:

![screen][docs/1.png]

### 2) Enable desired "blank" glyphs:

For this font, here's a list of characters I want to be non-spacing and non-marking:

> @ : / . C E H I K L M O P S T U Y c e h i k l m o p s t u y

**Note:** The above will allow me to type my domain name, real name, web address or e-mail, where only the "M" or "m" will produce a visible/marking character.

**Note:** I'm not applying blank characters to all glyphs because I'm going to subset only the characters above when generating the web font versions at [Font Squirrel](http://www.fontsquirrel.com/tools/webfont-generator) (using the "Expert" mode).

Double-click to "enable" each desired glyph. The end result should look something like this:

![screen][docs/2.png]

**Note:** After double clicking, you'll notice that the "Glyph Properties" window will assign that glyph default values:

![screen][docs/3.png]

### 2) Select only the blanks:

Using <kbd>Command</kbd> `+` <kbd>Click</kbd>, select all of the blank glyphs:

![screen][docs/4.png]

### 3) Make all the glyphs to have zero width:

Choose: `Tools` → `Action...` → `Metrics` → `Set width (0 C)`.

In the "Set width to" input field, type `0` and click "Ok".

![screen][docs/5.png]

**Note:** If prompted, click "yes" to apply to all selected glyphs.

### 4) Scale all the contours in glyphs to zero sized area:

Choose: `Tools` → `Action...` → `Contour` → `Scale`.

Check the "Proportional Scale" checkbox and type "0.01" into the "Horizontal Scale" input field.

**Do not** apply to entire font (as we only want to apply the scale to the selected glyphs).

![screen][docs/6.png]

**Note:** If prompted, click "yes" to apply to all selected glyphs.

Repeat three or more times.

### 5) Remove all hints, classes and kerning pairs:

Choose: `Tools` → `Action...` → `Hints and Guidelines` → `Remove hints/guides [BL N]`.

![screen][docs/7.png]

**Note:** If prompted, click "yes" to apply to all selected glyphs.

### 6) Remove all contours and points:

Choose: `Tools` → `Action...` → `Contour` → `CleanUp [E,4]` → `Simplify paths`.

Uncheck "Insert nodes at extremes (recommended)" box and type "1" into the "Simplify paths" input field.

![screen][docs/8.png]

**Note:** If prompted, click "yes" to apply to all selected glyphs.

### 7) Finished!

For what it's worth, here's the final look of the font when finished:

![screen][docs/final.png]

---

## Links and resources:

* [Graphic Design Stack Exchange: How to make a non-spacing and non-marking glyph?](http://graphicdesign.stackexchange.com/questions/25820/how-to-make-a-non-spacing-and-non-marking-glyph)
* [adobe-fonts / adobe-blank](https://github.com/adobe-fonts/adobe-blank/) and related [issue](https://github.com/adobe-fonts/adobe-blank/issues/1)
* [FontLab forums: How to make a non-spacing and non-marking glyph?](http://forum.fontlab.com/index.php?topic=8957)
* [jpkempf / zero-width-web-font](https://github.com/jpkempf/zero-width-web-font)
* [Adobe Blogs / Typblography / Introducing Adobe Blank](http://blogs.adobe.com/typblography/2013/03/introducing-adobe-blank.html)
* [The new Kellum method](http://scottkellum.com/2013/10/25/the-new-kellum-method.html)
* [FontLab Studio Pro: How to: Scale (1%) × 3 times](http://typophile.com/node/107942)