Once you've input the font info, exporting your font is as easy as:

![export](https://f.cloud.github.com/assets/218624/2118976/a4eb27ee-9133-11e3-890a-33af427c837d.gif)

### ~~UPDATE: [Export as OTF](http://superuser.com/questions/96390/difference-between-otf-open-type-or-ttf-true-type-font-formats)!~~

~~Note that you may get a warning box that says:~~

> [WARNING] <Hulse> The feature file OS/2 overrides TypoAscender and TypoDescender do not sum to the font em-square.

~~I think [that can be ignored](http://forum.fontlab.com/index.php?topic=3174.0).~~

Forget that!

The warning is happening because I did not have a ascender/descender value that added up to my UPM. [See here](http://forum.fontlab.com/index.php?topic=8766.0).

Also, OTF was adding a ton of extra leading/linegap to the bottoms of my glyphs. Like, wtf?

I tried TTF instead and that exported a perfectly contained glyph:

![poifect](https://f.cloud.github.com/assets/218624/2119127/fff5a744-9148-11e3-9e76-bab6675aa507.gif)

So, export as TTF; also, turn off "Fix Vertical Metrics" in Font Squirrel generator.