# Introduction

Adv3Lite is an alternative library for writing [Interactive Fiction](#a-brief-explanation-of-interactive-fiction) with [TADS 3](https://www.tads.org/), a C-like domain specific language designed for the coding of works of parser-driven Interactive Fiction.

Many works of interactive fiction involve several levels. In the case of TADS 3 the top level is the game code (that is, the code that implements the game or work of interactive fiction that the game author using TADS 3 is writing). At the bottom level is the TADS3 language, the virtual machine on which it runs (which then needs to be concretely implemented on an _interpreter_) and the compiler that translates programming code written in the TADS 3 language into bytecode that can be run on a TADS 3 interpreter.

The _library_ is then the set of common routines (implemented in a collection of TADS 3 source files) that sit between the language/compiler/virtual machine and the code that implements a specific game (for an example of the latter, see the TADS 3/adv3Lite implementation of the tiny [Cloak of Darkness](Cloak-of-Darkness) game). These routines implement much of the functionality that many if not most works of parser-based Interactive Fiction, including the parser (the code that interprets what players mean when they type something like LOOK AROUD or TAKE THE RED PEN or PUT THE RED PEN IN THE BLUE BOX) and the world model (basic features such as Rooms and the physical objects they may contain, moving around from one location to another, and allowing the player to take, drop, carry and relocate portable objects around without too obviously violating the basic laws of everyday physics, for example by attempting to put a container inside itself or walk through a locked door). 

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

In the first command, the player types **X** as the standard abbreviation for **EXAMINE**. The second command **I** is the common abbreviation for **INVENTORY**, meaning "please show me a list of what I'm carrying and wearing". Since this reveals that the player character is wearing a cloak, the player next types **X CLOAK** as a shorthand way of saying **EXAMINE THE CLOAK** (i.e., describe this cloak to me). Since there's only one cloak in scope, it's clear to the parser what the player intends; had there been several cloaks, the parser would have asked which one the player meant. The description of the foyer indicates that there exits to north, south and east, so the player next tries the command **GO NORTH** (which could have been abbreviated to just **NORTH** or **N**). The game responds by telling the player that they've just only just arrived, which is a way of preventing the player leaving the limited game map which implements only three locations. The player next attempts to **GO SOUTH**, which takes the player character into a room lacking sufficient light to see by. There are various things the player could attempt to do about this; here the player simply retreats by next entering the command **NORTH** to return to the Foyer, and then **WEST** to try out the sole remaining exit. At this point the player finds themselves in a cloakroom in which one hook remains. The earlier description of the cloak suggests that it might be responsible for the darkness in the room south of the Foyer, and since we're now in a cloakroom, this might be a good place to take off the cloak, which the player does with the command **DOFF CLOAK** (though **TAKE OFF CLOAK** or **TAKE CLOAK OFF** would have worked just as well). The player's next move could be either to **DROP CLOAK** (so that it ends up on the floor), or, more carefully to **HANG CLOAK ON PEG**, following which the player can return to the Foyer, try going south again, and this time see what's there.

A real work of Interactive Fiction would be a good deal more interesting and elaborate than this, but this minimalist Cloak of Darkness example serves to illustrate the principle.