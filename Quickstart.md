> Note to editors: the below is a WIP article whose goal is to get Allegro newbies up and running with minimal fuss. If we're migrating stuff here, I thought it'd be worth making the bare essentials easily accessible. I still think the full-blown articles for each installation method should be migrated here too. -dthompson

Read on to get up-and-running with Allegro quickly.

It's assumed that you already have some knowledge of C or C++, and have a compiler installed - if not, see [Learning C and C++](#TODO).

## Installation

Installing Allegro as a binary package is the easiest method for most operating systems.

Choose your weapon:

<details>
<summary>Linux</summary>

#### Ubuntu 18.04+ (or derivatives thereof)

```bash
sudo apt install liballegro*5.2 liballegro*5-dev
```

#### Fedora

```bash
sudo dnf install allegro5*
```

#### Others

Binary packages may be available for your distro; feel free to add them here if so. Otherwise, [see below](#none-of-the-above).

</details>

<details>
<summary>macOS</summary>

#### Install with [Homebrew](https://brew.sh/)

```bash
brew install allegro
```

</details>

<details>
<summary>Windows</summary>

#### Visual Studio 2015+

Install using [NuGet](https://www.nuget.org/) in PowerShell:

```ps1
Install-Package Allegro
```

#### MinGW

* Download one of the dynamically-linked MinGW releases from the [GitHub release list](https://github.com/liballeg/allegro5/releases).
* Extract the relevant directories into your MinGW install's include & library paths.

**Note:** MinGW is one of the few binary distributions of Allegro offered with static linking. We'll be compiling a program below that assumes you're using the dynamically-linked libraries, however.

</details>

<details>
<summary>Android</summary>

#### Install with Maven

Setting up Allegro on Android is a bit trickier. See the [Maven repository](https://github.com/liballeg/android).

</details>

<details>
<summary>iOS</summary>

#### Install from source using XCode

Setting up Allegro for iOS is a bit trickier. See the [iOS README](https://github.com/liballeg/allegro5/blob/master/README_iphone.txt).

**TODO:** [Adapt from this.](https://wiki.allegro.cc/index.php?title=IOS_and_Allegro_5)

</details>

<details>
<summary>Something else</summary>

#### Install from source

If you're running another OS or want to do something that's not possible with the provided binary packages (eg. static linking often isn't trivial with them), you'll need to [build Allegro from source](#TODO).

</details>

## Hello World

Once you've installed Allegro, you can check that it compiles into a simple program.

![Screenshot of a black window with "Hello world!" shown in white in the top-left corner](https://dougthompson.co.uk/img/helloworld.png)

The program will just display the above window and exit when any key is pressed.

Create `hello.c` with the below code:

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

### Compiling and running it

#### Linux / macOS / Windows (MinGW)

With GCC:

```bash
gcc hello.c -o hello $(pkg-config allegro-5 allegro_font-5 --libs --cflags)
./hello
```

#### Windows (Visual Studio)

TODO: [Adapt from this.](https://wiki.allegro.cc/index.php?title=Windows,_Visual_Studio_2015_and_Nuget_Allegro_5)

## What next?

Congratulations - you've got a working program! (hopefully.)

If you want to learn more about Allegro, have a look at [the tutorials](#TODO) or dive straight into [the reference manual](https://liballeg.org/a5docs/trunk/).

#### Getting help

* [Frequently Asked Questions (FAQ)](#TODO)
* [Allegro on StackOverflow](https://stackoverflow.com/questions/tagged/allegro+or+allegro5) (Q&A)
* [Search](https://www.allegro.cc/forums/search/) the [Allegro.cc forums](https://www.allegro.cc/forums/)
* [GitHub issues](https://github.com/liballeg/allegro5/issues) - useful to check for outstanding bugs