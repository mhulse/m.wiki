---

**TIP:** If you're stuck, just [find a popular web font online](http://netdna.bootstrapcdn.com/font-awesome/4.0.3/fonts/fontawesome-webfont.ttf), maybe one that's similar to the font you're creating, and download the `ttf` version. From there, FLS offers a really convenient "COPY" button which allows you to copy to/from one font to another:

![copy](https://f.cloud.github.com/assets/218624/2118947/95ec4362-912f-11e3-9c2f-e0b99c865f10.png)

Now, this is very important! For this logo font, these numbers are **perfect** in terms of spacing (at least on a mac); this should explain what I mean:

![perfecto](https://f.cloud.github.com/assets/218624/2119095/d73924d8-9144-11e3-996f-89bbce616b2b.gif)

Quick preview like so:

![preview](https://f.cloud.github.com/assets/218624/2119097/03b25d22-9145-11e3-91ce-3e2743b5d60f.gif)

I've struggled for the longest time with extra space above/below my icon fonts. The trick was removing the `linegap` values (setting them to `0`) and making sure that the ascender/descender values add up to my UPM value (`1000`). Additionally, I remember reading somewhere that the descender should be a negative value (not `0`) so that's why I use `-1`.

# IMPORTANT: DO NOT USE OTF!

The otf format added extrea linegap/leading info that I could not get rid of (there was ton of extra space below the font, even when I zeroed that out).

I decided to use TTF instead, and, I assume, because that's less robust format, that hidden data must not get added. I also told Font Squirrel to not "Fix Vertical Metrics".