Premultiplied alpha is mentioned a fair bit in game programming circles and can be confusing to newbies. It means that each pixel's component colors (red, green and blue) are multiplied by its opacity (alpha) at some point before it is drawn:

```
r = r * a
g = g * a
b = b * a
```

The most common questions about this are "wouldn't this just make the semi-transparent parts of the image darker?" - or more curtly "why bother?"

See the below articles:

* [Shawn Hargreaves: Premultiplied alpha](https://blogs.msdn.microsoft.com/shawnhar/2009/11/06/premultiplied-alpha/)
* [The Allegro reference manual's bit on the subject](https://liballeg.org/a5docs/trunk/graphics.html#al_load_bitmap_flags)

*Important fact: the chap who wrote the above blog post also [wrote Allegro 1.0](https://www.allegro.cc/forums/thread/573313/574083#target). Buy him a beer.*