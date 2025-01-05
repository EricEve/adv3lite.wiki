# The Documentation Provided

Adv3Lite comes with a substantial bundle of [documentation](https://faroutscience.com/adv3lite_docs/index.htm), which may be broadly divided into two groups:

Reference Documentation:

* _The Adv3Lite Library Manual_ (a comprehensive guide to all the library features, including the supplied extensions)
* _The Adv3Lite Library Reference Manual_ (which is machine-generated from the source files and the comments therein)
* _The TADS 3 System Manual_ (Mike Roberts's comprehensive guide to the TADS 3 language and its intrinsic classes)
* _Introduction to HTML TADS_ (Mike Roberts's explanation of how HTML markup can be used to format the text displayed by TADS games)

Tutorials

* _Learning TADS 3 with Adv3Lite_ (a systematic exposition of the main language and library features)
* _Adv3Lite Tutorial_ (a less systematic walkthrough of creating three games of increasing complexity)

To access the documentation, first install the latest release, typically to `Documents\TADS 3\Extensions`. Then, navigate to the docs folder and open the index.htm in a browser. You may want to bookmark the page for future use. This index.htm file gives you the adv3Lite Bookshelf containing links to all the other adv3Lite documentation.

Most new users will probably do best to start with [Learning TADS 3 with adv3Lite](../tree/master/docs/learning/LearningT3Lite.pdf), which covers the core of what you need to know both about the TADS 3 language and the adv3Lite library, and then go on to use the reference material to refresh their memory and/or find out about some of the more advanced/less commonly used features of TADS 3 and adv3Lite. Some experienced users of TADS 3 already familiar with adv3 may prefer to leap straight into the Adv3Lite Library Manual as the fastest way for them to get up to speed on how adv3Lite differs from adv3.

# A Very Short Primer

## Key Programming Concepts

TADS 3 is an object-oriented language akin to C++ and C#, but easier to use than either. This means that the bulk of code written in TADS 3 is concerned with defining either classes (which define the common behaviour of the specific objects that instantiate them) or specific objects. The distinction between classes and objects in TADS 3 is less than in many other object-oriented languages in that new methods and properties can be defined (or overridden) directly on specific objects.

Objects in TADS 3 are used both to represent physical objects in the game world, and abstract mechanisms that help games to function. For the purposes of this primer we shall focus exclusively on the former.

In addition to objects and classes, TADS 3 can (and the adv3Lite library does) define functions which are not specific to any object or class.

## The World Model

Adv3Lite implements a world model similar to that of several other Interactive Fiction authoring system. At the top level, the map on which the game takes place is implemented as one or more simulated physical locations called _rooms_ (which may be rooms within a house but could just as well be outdoor locations). Following long-standing IF (interactive fiction) convention a _room_ is taken to be a discrete unit of space representing the protagonist's immediate environment, namely what the protagonist can see, hear, smell, touch and interact with while he or she remains in that location. The protagonist (or player character) can move from one room to another through connections defined by the game author. Traditionally this is done by the player issuing commands to move in compass directions (with the addition of IN, OUT, UP and DOWN, and sometimes, where appropriate, PORT, STARBOARD, FORE and AFT). In adv3Lite all such locations are instances of the Room class. Travel between rooms may be direct, or via various kinds of connector such as doors, passages, or stairs, which may impose conditions on travel (e.g., you can't travel through a closed door that is locked).

Every other physical object simulated in an adv3Lite game is represented by a programming object of the Thing class (or of a subclass of Thing, such as Fixture). Things can be used to simulate anything from a tiny pebble to a bed to a distant mountain to another actor (or NPC = Non-Player Character) in the game, although one would often use a subclass of Thing for some of these purposes. Objects defined with the Thing class tend to be portable objects the player character can pick up and carry around. This can be changed by defining `isFixed = true` on the Thing in question, but most game code will find it more convenient to use a subclass of Thing such as Fixture to achieve this effect.

Adv3Lite also follows the fairly standard IF _containment model_ whereby some physical objects (Things) can be placed on, in, under or behind others of the appropriate type (for example, objects can be placed _in_ a Container or _on_ a Surface).

## Sample Object Definitions

A very basic definition of a pair of rooms the player character could travel between might look like this:

```
hall: Room 'Hall'
   "This is the hall. The lounge lies to the west. "

   west = lounge
;

lounge: Room 'Lounge'
   "This is the lounge. The hall lies to the east. "

    east = hall
;
```

Note that in each case the object definition starts with the programmatic name of the object (here the room) in question, `hall` or `lounge`, and is terminated with semicolon. The object's name is in each case followed by a colon followed by the object's class, here `Room`. The text that follows in a single-quoted string, `'Hall'` or `'Lounge'` defines the Room's roomTitle property (which is displayed when the Player Character enters the room or the player issues a LOOK command). The text that follows in a double-quoted string, such as `"This is the hall. The lounge lies to the west. "`, defines the Room's desc property, the room's description that is displayed following its name. Finally the west property of the hall is pointed to the lounge, and the east property of the lounge to the hall, so that the player character can move west and east between them.

Finally, one could populate the lounge with a few physical objects by following its definition with object definitions like the following:

```
+ table: Surface 'small table; wooden'
   "It's just a small wooden table. "
;

++ newspaper: Thing 'newspaper; of[prep] daily; garble copy paper'
   "It's a copy of the Daily Garble. "

   readDesc = "You flick though it and find it's full of the usual gossip, half-truths, and downright disinformation ."
;

+ sofa: Platform 'sofa; long blue comfortable; settee'
   "It's a long blue sofa that looks quite comfortable. "

    isFixed = true
    cannotTakeMsg = 'It\'s far too heavy for you to just pick up and carry around. '

    specialDesc = "A long blue sofa occupies quite a bit of the room. "
;
```

The + in front of the table locates it in the lounge (the immediately preceding object not preceded with a +). The ++ in front of the newspaper locates it on top of the table (defined to be of class Surface - something we can put things on). The sofa has only one + to show that it's located in the lounge, not on the table, and is of the Platform class, which makes it something one can not only put things on but get on. Defining `isFixed = true` on the sofa prevents the player character from picking it up and carrying it around, while the sofa's `cannnotTakeMsg` is what will be displayed in response to a TAKE SOFA command. The backslash in "It\'s" escapes the ' in the single-quoted string (without it, the TADS 3 compiler would take the apostrophe in it's as terminating the string). The sofa's `specialDesc` defines an additional paragraph of text that will be displayed in the room description. The newspaper's `readDesc` is what will be displayed in response to a READ NEWSPAPER command. The text in double-quoted strings on the second line of each of these object definitions (e.g., "It's just a small wooden table. ") once again defines the `desc` property, in these cases, what will be displayed in response to an EXAMINE command (such as EXAMINE TABLE or just X TABLE for short).

This just leaves the rather cryptic looking single-quoted strings that immediately follow the class names in each case, such as 'newspaper; of[prep] daily; garble copy paper'. These all define their object's `vocab` property, which, in these examples, is divided into two or three sections separated by semicolons. The first section ('small table', 'newspaper' or 'sofa') defines the object's display name (i.e., the name the game will use to refer to the object when displaying messages about it to the player; for example, if the player were to issue a TAKE NEWSPAPER command followed by an INVENTORY command, the game would respond to the latter with "You are carrying a newspaper. ")

At the same time, this first section (the words before the first semicolon) enable the player to use the same words to refer to the sane objects in their commands, so that the parser will understand what is meant by TAKE SMALL TABLE or EXAMINE NEWSPAPER or GET ON SOFA. But the player may also use other words to describe the same objects, especially words that are mentioned in those objects' descriptions. So, for example, players might type GET ON LONG BLUE SOFA or TAKE WOODEN TABKE or READ COPY OF THE DAILY GARBLE, and we need to make sure such commands will be understood as intended. That is what the second and third sections of the vocab property are for. The second section (between the first and second semicolons) defines a list of additional _adjectives_ that players can use to refer to the object in question, while the third section (the words after the second semicolon) lists the additional _nouns_ that can be used for the same purpose. Finally, the '[prep]' after 'of' in the newspaper's vocab marks 'of' as a preposition, so we can refer to the newspaper as COPY OF DAILY GARBLE but not just OF.

For further examples of how all this might function in the context of a piece of interactive fiction implemented in adv3Lite, in the context of a complete but tiny game that contains the other code needed for it to actually compile and run, see the heavily annotated source code listing for the adv3Lite version of [Cloak of Darkness](Cloak-of-Darkness).

There is a great deal more to learn about TADS 3 and adv3Lite than this if you want to write works of interactive fiction that are at all interesting, but a great deal of game authorship in TADS 3/adv3Lite involves defining objects along the lines indicated here, so if you can master that, you'll be off to a good start.
