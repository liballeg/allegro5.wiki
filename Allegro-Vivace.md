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

This is a tutorial aimed at helping people learn how to write games in C/C++ for various platforms (e.g. Windows, macOS, Linux and others), using the Allegro 5 game programming library.

Its goal is to introduce the reader to the Allegro 5 game programming library and basic game programming concepts that are of importance.

<details>
<summary>Why "vivace"?</summary>
<br>

This tutorial is based on an ancient (but brilliant) tutorial of the same name, written by George Foot, which is [still available to read](http://www.glost.eclipse.co.uk/gfoot/vivace/vivace.html) should you fancy seeing how Allegro used to look.

*Allegro*, as you may know, is also a musical tempo marking - meaning *fast, quick, lively*. *Vivace* (vee-vah-chay) is the tempo marking just above *allegro*, and *allegro vivace* is even faster. You might see where we're going with this...
</details>

### Target audience

This tutorial assumes at least a basic knowledge of [[C/C++ programming|Learning C]]. It also assumes that you know what Allegro 5 is, where to get it and how to install and set it up so that it works with the compiler of your choice. If you haven't done that, [[read the Quickstart|Quickstart]].

### Before we start...

> **TODO:** trim this; it's far wordier than necessary. Put the additional detail in a `<details>` dropdown.

This tutorial is employing a top-down approach, which means that we begin with broad and general concepts that are important to understand when trying to create your first game and then delve deeper into how you actually implement these concepts using Allegro 5.

Reading only this tutorial won't be enough though. It is always a good idea to consult the manual when new things are introduced to learn about the intricacies that is outside this tutorial's scope. The examples included in the Allegro 5 distribution are also a good resource for learning how to use the library, as they often focus on one detail of the library in an often straight-forward manner. It is also important to try out everything yourself. Play around with the soure code, and try to make it your own. A lot of what you need to know is often learnt best by experience.

A general piece of advice is to start small. Don't aim to create a complete game at first. Begin with the parts that make up a game, like making things move, responding to user input, etc. The first games you create should be simple, but they don't necessarily have to be clones of Pong or Tetris. Try to think of a fun game mechanic and implement that. When the core gameplay is done, only then should you focus your attention on the details and polishing. A common mistake is to try to create an RPG (or worse, an MMORPG) as your first serous attempt at creating games. If you're not a genius, it's often too hard without the right amount of experience.

A big issue in writing games is inspiration -- if you can't think of something to write, then you can't write it. At first you will probably either not think of anything, or think of too many ideas which seem far too complicated to implement. If you can't think of anything, relax and read this tutorial. Use the example programs as a base, add new things to them and personalise them. As you read through you will get a better idea of what can and cannot be done. Look at commercial games, too -- see if you can firstly see how they do what they do, and secondly improve upon them. Don't assume it's completely out of reach -- as you gain experience you will be able to see different ways of doing things. Remember, the authors wrote it somehow; it must be possible.

If your ideas are too complicated, the above point applies again -- the more games you write, the better you are at writing them and the more games you are able to write. In almost all situations for beginners, the key point is to start simple and get a working game early on, then build up from there. This technique does have its disadvantages but for now it should be fine.

Last of all, games are supposed to be fun; that's their purpose. You cannot write a fun game if you're not enjoying writing it. Good luck!

## *snip*

> TODO.