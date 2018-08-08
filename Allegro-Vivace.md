> **Incomplete:** Vivace never got completed on the old wiki; I'm currently in the process of correcting this. -dthompson

### Contents

1. [Introduction](#introduction)
1. [Basic game structure](#basic-game-structure)
1. [Graphics](#graphics)
1. [Input](#input)
1. [Sound](#sound)
1. [Gameplay](#gameplay)
1. [What next?](#what-next)

## Introduction

This tutorial aims to introduce you to cross-platform game programming in C/C++ using Allegro.

In addition to teaching you the basics of Allegro's API, we'll have a look at some common concepts, patterns and pitfalls in program structure and game design.

As with most of this wiki, we'll assume you have some basic knowledge of [[C/C++ programming|Learning C]] and have a compiler set up with Allegro installed. If not, [[read the Quickstart|Quickstart]] first.

<details>
<summary>Why 'vivace'?</summary>
<br>

This tutorial is based on an ancient (but brilliant) tutorial of the same name, written by George Foot, which is [still available to read](http://www.glost.eclipse.co.uk/gfoot/vivace/vivace.html) should you fancy seeing how Allegro used to look.

*Allegro*, as you may know, is also a musical tempo marking - meaning *fast, quick, lively*. *Vivace* (vee-vah-chay) is the tempo marking just above *allegro*, and *allegro vivace* is even faster. You might see where we're going with this...
</details>
<br>

The conductor is now raising his baton, so we'll get started.

## Basic game structure

We'll begin by reminding ourselves of the "Hello World" program from the Quickstart:

<details>
<summary>View source</summary>

```c
#include <allegro5/allegro5.h>
#include <allegro5/allegro_font.h>

int main()
{
    al_init();
    al_install_keyboard();

    ALLEGRO_TIMER* timer = al_create_timer(1.0 / 30.0);
    ALLEGRO_EVENT_QUEUE* queue = al_create_event_queue();
    ALLEGRO_DISPLAY* disp = al_create_display(320, 200);
    ALLEGRO_FONT* font = al_create_builtin_font();

    al_register_event_source(queue, al_get_keyboard_event_source());
    al_register_event_source(queue, al_get_timer_event_source(timer));

    bool redraw = true;
    ALLEGRO_EVENT event;

    al_start_timer(timer);
    while(1)
    {
        al_wait_for_event(queue, &event);

        if(event.type == ALLEGRO_EVENT_TIMER)
            redraw = true;
        else if((event.type == ALLEGRO_EVENT_KEY_DOWN) || (event.type == ALLEGRO_EVENT_DISPLAY_CLOSE))
            break;

        if(redraw && al_is_event_queue_empty(queue))
        {
            al_clear_to_color(al_map_rgb(0, 0, 0));
            al_draw_text(font, al_map_rgb(255, 255, 255), 0, 0, 0, "Hello world!");
            al_flip_display();

            redraw = false;
        }
    }

    al_destroy_font(font);
    al_destroy_display(disp);
    al_destroy_timer(timer);
    al_destroy_event_queue(queue);

    return 0;
}
```
</details>
<br>

There's already quite a lot going on here, so let's explain it:

### Initialization

The first portion of the code sets up the bits of Allegro that are necessary to display the window, show the "hello world" text, and then quit when the user presses a key. We'll go over the most important bits:

```c
al_init();
```

Allegro has to set up some bare essentials before you use any of its functions - [with some exceptions](https://liballeg.org/a5docs/trunk/native_dialog.html#al_show_native_message_box). `al_init()` does this.

```c
al_install_keyboard();
```

Believe it or not, accepting keyboard input to your program isn't mandatory! This sets that up.

```c
ALLEGRO_TIMER* timer = al_create_timer(1.0 / 30.0);
ALLEGRO_EVENT_QUEUE* queue = al_create_event_queue();
```

We need a timer and a queue to ensure the game runs at a consistent speed; we'll come back to this later on.

*For bonus points, guess what `1.0 / 30.0` is referring to...*

```c
ALLEGRO_DISPLAY* disp = al_create_display(320, 200);
```

This tells Allegro to create a 320x200 pixel window. If you're on a newer Mac with a retina display, this may be small! Fret not - we'll remedy this later on.

```c
ALLEGRO_FONT* font = al_create_builtin_font();
```

Allegro can read in various font formats (including TTF) - but for simplicity's sake, we've used the built-in pixel font that comes with it.

```c
al_register_event_source(queue, al_get_keyboard_event_source());
al_register_event_source(queue, al_get_timer_event_source(timer));
```

We'll get on to Allegro's events system shortly. These lines effectively say that we're interested in reacting to keyboard events in addition to the timer we set up earlier.

### The main loop

---

We've covered quite a lot with the "hello world" example, but there are already some things that'll need changing if we're going to go far beyond a simple hello.

Perhaps most importantly, we aren't performing any checks in our initialization - which means the program could crash without explanation in the case of a minor error!

So, let's spruce it up:

<details>
<summary>View source</summary>

```c
#include <allegro5/allegro5.h>
#include <allegro5/allegro_font.h>

int main()
{
    if(!al_init())
    {
        printf("couldn't initialize allegro\n");
        return 1;
    }

    if(!al_install_keyboard())
    {
        printf("couldn't initialize keyboard\n");
        return 1;
    }

    ALLEGRO_TIMER* timer = al_create_timer(1.0 / 30.0);
    if(!timer)
    {
        printf("couldn't initialize timer\n");
        return 1;
    }

    ALLEGRO_EVENT_QUEUE* queue = al_create_event_queue();
    if(!queue)
    {
        printf("couldn't initialize queue\n");
        return 1;
    }

    ALLEGRO_DISPLAY* disp = al_create_display(320, 200);
    if(!display)
    {
        printf("couldn't initialize display\n");
        return 1;
    }

    ALLEGRO_FONT* font = al_create_builtin_font();
    if(!font)
    {
        printf("couldn't initialize font\n");
        return 1;
    }

    al_register_event_source(queue, al_get_keyboard_event_source());
    al_register_event_source(queue, al_get_timer_event_source(timer));

    bool done = false;
    bool redraw = true;
    ALLEGRO_EVENT event;

    al_start_timer(timer);
    while(1)
    {
        al_wait_for_event(queue, &event);

        switch(event.type)
        {
            case ALLEGRO_EVENT_TIMER:
                // game logic goes here.
                redraw = true;
                break;

            case ALLEGRO_EVENT_KEY_DOWN:
            case ALLEGRO_EVENT_DISPLAY_CLOSE:
                done = true;
                break;
        }

        if(done)
            break;

        if(redraw && al_is_event_queue_empty(queue))
        {
            al_clear_to_color(al_map_rgb(0, 0, 0));
            al_draw_text(font, al_map_rgb(255, 255, 255), 0, 0, 0, "Hello world!");
            al_flip_display();

            redraw = false;
        }
    }

    al_destroy_font(font);
    al_destroy_display(disp);
    al_destroy_timer(timer);
    al_destroy_event_queue(queue);

    return 0;
}
```
</details>
<br>

We're already up to a beefy 90 lines of code! I do hope you're still with us. Read on.

## Graphics

> TODO

## Input

> TODO

## Sound

> TODO

## Gameplay

> TODO

## Epilogue

Well done for getting this far. But now, the bad news: reading only this tutorial won't be enough!

The examples included in the Allegro 5 distribution are also a good resource for learning how to use the library, as they often focus on one detail of the library in an often straight-forward manner. It is also important to try out everything yourself. Play around with the source code you compiled above, and try to make it your own. A lot of what you need to know is often learnt best by experience.

A general piece of advice is to start small. Don't aim to create a complete game at first. Begin with the parts that make up a game, like making things move, responding to user input, etc. The first games you create should be simple, but they don't necessarily have to be clones of Pong or Tetris. Try to think of a fun game mechanic and implement that. When the core gameplay is done, only then should you focus your attention on the details and polishing. A common mistake is to try to create an RPG (or worse, an MMORPG) as your first serous attempt at creating games. If you're not a genius, it's often too hard without the right amount of experience.

A big issue in writing games is inspiration -- if you can't think of something to write, then you can't write it. At first you will probably either not think of anything, or think of too many ideas which seem far too complicated to implement. If you can't think of anything, relax and read this tutorial. Use the example programs as a base, add new things to them and personalise them. As you read through you will get a better idea of what can and cannot be done. Look at commercial games, too -- see if you can firstly see how they do what they do, and secondly improve upon them. Don't assume it's completely out of reach -- as you gain experience you will be able to see different ways of doing things. Remember, the authors wrote it somehow; it must be possible.

If your ideas are too complicated, the above point applies again -- the more games you write, the better you are at writing them and the more games you are able to write. In almost all situations for beginners, the key point is to start simple and get a working game early on, then build up from there. This technique does have its disadvantages but for now it should be fine.

Last of all, games are supposed to be fun; that's their purpose. You cannot write a fun game if you're not enjoying writing it.

Good luck!<br>
-- Your friendly neighbourhood wiki writers