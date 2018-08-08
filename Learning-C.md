> Note to editors: '+' characters evaluate to spaces in wiki titles. Brilliant. -dthompson

If you're going to use Allegro, you'll need a grasp of the [C](https://en.wikipedia.org/wiki/C_(programming_language)) and/or [C++](https://en.wikipedia.org/wiki/C%2B%2B) programming languages.

Teaching C/C++ is beyond the scope of this wiki; most of the concepts we discuss here will assume you understand at least one of them. However, there are various tutorials elsewhere to help you get started quickly.

**TODO:** find and link a modern tutorial (in addition to those on the old wiki)
* [Try C in your browser](https://repl.it/languages/C)

**TODO:** add note on other language bindings

### Aside: why does Allegro use C/C++?

Allegro is a relatively *low-level library*. This means that it gives you - the programmer - a large amount of control over how your game runs. There's no game engine or framework; it's up to you to write those!

Given the amount of power that Allegro's philosophy demands, it'd therefore be silly not to base Allegro on a powerful programming language. The language chosen was **C** - because of its ubiquity, relative simplicity, and of course its [high power level](http://www.simplysyndicated.com/wp-content/uploads/2011/12/Over9000.jpg) in that it provides uninhibited access to memory and hardware.

C++ is (for the most part) a superset of C - that is, it's C with additional functionality. You can therefore use Allegro with either language.

In summary, this means that when you use Allegro, you have a *ton* of control over how your game runs. This is, of course, a double-edged sword: with great power comes great responsibility.