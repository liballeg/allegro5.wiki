[[◀ Basic game structure|Allegro Vivace: Basic game structure]]

---

It's time to make our program output something that doesn't make you want to scream *"Cripes! My computer's being assimilated by the ghost of the [Amiga](https://en.wikipedia.org/wiki/Amiga_500)!"*

In other words, we're going to attempt to make it look good. Meet Mysha:

![Mysha](https://dougthompson.co.uk/img/mysha.png)

If you've had a look through Allegro's [example programs](https://github.com/liballeg/allegro5/tree/master/examples), you may already be familiar.

Our program is soon to feature this rodent, so download the above image to the same directory as your `hello.c` file. Make sure it's saved as `mysha.png`.

### Loading and displaying images

[Load the image](https://liballeg.org/a5docs/trunk/graphics.html#al_load_bitmap) as part of your program's initialization by adding the following code before the main `while` loop starts:

```c
ALLEGRO_BITMAP* mysha = al_load_bitmap("mysha.png");
if(!mysha)
{
    printf("couldn't load mysha\n");
    return 1;
}
```

At the end of the program, add a corresponding call to [`al_destroy_bitmap()`](https://liballeg.org/a5docs/trunk/graphics.html#al_destroy_bitmap):

```c
al_destroy_bitmap(mysha);

al_destroy_font(font);
al_destroy_display(disp);
al_destroy_timer(timer);
al_destroy_event_queue(queue);
```

Then compile and run your program. However, you should prepare yourself for disappointment; the program's window will immediately disappear and you'll note the `printf()` doing its job in your terminal window:

```
couldn't load mysha
```

The reason being: we need to use the image addon. You'll need to get used to applying addons as needed, and what better reason to learn than for a fluffy albino scavenger?

#### Applying an addon

Add `allegro5/allegro_image.h` as an include; you should now have four:

```c
#include <stdio.h>
#include <allegro5/allegro5.h>
#include <allegro5/allegro_font.h>
#include <allegro5/allegro_image.h>
```

Secondly, before the call to [`al_load_bitmap()`](https://liballeg.org/a5docs/trunk/graphics.html#al_load_bitmap), you'll need to use [`al_init_image_addon()`](https://liballeg.org/a5docs/trunk/image.html#al_init_image_addon):

```c
if(!al_init_image_addon())
{
    printf("couldn't initialize image addon\n");
    return 1;
}

ALLEGRO_BITMAP* mysha = al_load_bitmap("mysha.png");
// ...
```

Additionally, you'll need to keep a slightly-altered "compile and run" command to hand, as you'll need to instruct it to [link](https://en.wikipedia.org/wiki/Linker_(computing)) the image addon.

If you're not using Visual Studio, this will most likely do the trick:

```bash
gcc hello.c -o hello $(pkg-config allegro-5 allegro_font-5 allegro_image-5 --libs --cflags)
./hello
```

Otherwise, see [[Visual Studio project setup]].

#### Displaying the image

Now compile and run the program. There's Mysha!

![Mysha isn't here.](https://dougthompson.co.uk/img/helloworld-big.png)

Psyche - you've only loaded her. You must now render her! Update your render code by adding a call to [`al_draw_bitmap()`](https://liballeg.org/a5docs/trunk/graphics.html#al_draw_bitmap) above [`al_flip_display()`](https://liballeg.org/a5docs/trunk/display.html#al_flip_display):

```c
al_clear_to_color(al_map_rgb(0, 0, 0));
al_draw_text(font, al_map_rgb(255, 255, 255), 0, 0, 0, "Hello world!");

al_draw_bitmap(mysha, 100, 100, 0);

al_flip_display();
```

Then compile and run again. Mysha should grace you with her presence.

![Blessed be the mouse.](https://dougthompson.co.uk/img/helloworld-mysha.png)

> TODO