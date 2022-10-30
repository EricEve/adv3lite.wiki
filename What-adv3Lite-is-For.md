# Introduction

Adv3Lite is an alternative library for writing [Interactive Fiction](#A Brief Explanation of Interactive Fiction) with [TADS 3](https://www.tads.org/), a C-like domain specific language designed for the coding of works of parser-driven Interactive Fiction.

Many works of interactive fiction involve several levels. In the case of TADS 3 the top level is the game code (that is, the code that implements the game or work of interactive fiction that the game author using TADS 3 is writing). At the bottom level is the TADS3 language, the virtual machine on which it runs (which then needs to be concretely implemented on an _interpreter_) and the compiler that translates programming code written in the TADS 3 language into bytecode that can be run on a TADS 3 interpreter.

The _library_ is then the set of common routines (implemented in a collection of TADS 3 source files) that sit between the language/compiler/virtual machine and the code that implements a specific game (for an example of the latter, see the TADS 3/adv3Lite implementation of the tiny [Cloak of Darkness](/wiki/Cloak of Darkness) game). These routines implement much of the functionality that many if not most works of parser-based Interactive Fiction, including the parser (the code that interprets what players mean when they type something like LOOK AROUD or TAKE THE RED PEN or PUT THE RED PEN IN THE BLUE BOX) and the world model (basic features such as Rooms and the physical objects they may contain, moving around from one location to another, and allowing the player to take, drop, carry and relocate portable objects around without too obviously violating the basic laws of everyday physics, for example by attempting to put a container inside itself or walk through a locked door). 

# A Brief Explanation of Interactive Fiction
Parser-Based Interactive Fiction (aka 'Text Adventure') is, in its simplest form, a kind of purely text-based game in which the player enters commands at the command prompt (in principle, any command they like; in practice, one of the fairly restricted types of command the game is at all likely to understand) and the game responds with textual output describing the result.

For example, the opening moves of the Cloak of Darkness game might look something like this (with the player's input shown on lines starting **\>**):


>Hurrying through the rainswept November night, you’re glad to see the bright lights of the Opera House. It’s surprising that there aren’t more people about but, hey, what do you expect in a cheap demo game...? 
>
>Cloak of Darkness  
>A basic IF demonstration.  
>
>Version 1 
>
>**Foyer of the Opera House**  
>You are standing in a spacious hall, splendidly decorated in red and gold, with glittering chandeliers overhead. The entrance from the street is to the north, and there are doorways south and west. 
>
>**>X ME**  
>You see nothing special about you. 
>
>**>I**  
>You are wearing a velvet cloak.
>
>**>X CLOAK**  
>A handsome cloak, of velvet trimmed with satin, and slightly spattered with raindrops. Its blackness is so deep that it almost seems to suck light from the room. 
>
>**>GO NORTH**  
>You’ve only just arrived, and besides, the weather outside seems to be getting worse. 
>
>**>GO SOUTH**  
>**In the dark**  
>It is pitch black; you can’t see a thing. 
>
>**>NORTH**  
>**Foyer of the Opera House**  
>You are standing in a spacious hall, splendidly decorated in red and gold, with glittering chandeliers overhead. The entrance from the street is to the north, and there are doorways south and west. 
>
>**>WEST**  
>**Cloakroom**  
>The walls of this small room were clearly once lined with hooks, though now only one remains. The exit is a door to the east. 
>
>**>DOFF CLOAK**  
>Okay, You’re no longer wearing the velvet cloak. 
>