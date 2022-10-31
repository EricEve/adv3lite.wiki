# The Documentation Provided

Adv3Lite comes with a substantial bundle of documentation, which may be broadly divided into two groups:

Reference Documentation:

* _The Adv3Lite Library Manual_ (a comprehensive guide to all the library features, including the supplied extensions)
* _The Adv3Lite Library Reference Manual_ (which is machine-generated from the source files and the comments therein)
* _The TADS 3 System Manual_ (Mike Roberts's comprehensive guide to the TADS 3 language and its intrinsic classes)
* _Introduction to HTML TADS_ (Mike Roberts's explanation of how HTML markup can be used to format the text displayed by TADS games)

Tutorials

* _Learning TADS 3 with Adv3Lite_ (a systematic exposition of the main language and library features)
* _Adv3Lite Tutorial_ (a less systematic walkthrough of creating three games of increasing complexity)

Most new users will probably do best to start with [Learning TADS 3 with adv3Lite](../tree/master/docs/learning/LearningT3Lite.pdf), which covers the core of what you need to know both about the TADS 3 language and the adv3Lite library, and then go on to use the reference material to refresh their memory and/or find out about some of the more advanced/less commonly used features of TADS 3 and adv3Lite. Some experienced users of TADS 3 already familiar with adv3 may prefer to leap straight into the Adv3Lite Library Manual as the fastest way for them to get up to speed on how adv3Lite differs from adv3.

# A Very Short Primer

## Key Programming Concepts

TADS 3 is an object-oriented language akin to C++ and C#, but easier to use than either. This means that the bulk of code written in TADS 3 is concerned with defining either classes (which define the common behaviour of the specific objects that instantiate them) or specific objects. The distinction between classes and objects in TADS 3 is less than in many other object-oriented languages in that new methods and properties can be defined (or overridden) directly on specific objects.

Objects in TADS 3 are used both to represent physical objects in the game world, and abstract mechanisms that help games to function. For the purposes of this primer we shall focus exclusively on the former.

In addition to objects and classes, TADS 3 can (and the adv3Lite library does) define functions which are not specific to any object or class.

## The World Model

Adv3Lite implements a world model similar to that of several other Interactive Fiction authoring system. At the top level, the map on which the game takes place is implemented as one or more simulated physical locations called _rooms_ (which may be rooms within a house but could just as well be outdoor locations). Following long-standing IF (interactive fiction) convention a _room_ is taken to be a discrete unit of space representing the protagonist's immediate environment, namely what the protagonist can see, hear, smell, touch and interact with while he or she remains in that location. The protagonist (or player character) can move from one room to another through connections defined by the game author. Traditionally this is done by the player issuing commands to move in compass directions (with the addition of IN, OUT, UP and DOWN, and sometimes, where appropriate, PORT, STARBOARD, FORE and AFT). In adv3Lite all such locations are instances of the Room class. Travel between rooms may be direct, or via various kinds of connector such as doors, passages, or stairs, which may impose conditions on travel (e.g., you can't travel through a closed door that is locked).

Every other physical object simulated in an adv3Lite game is represented by a programming object of the Thing class (or of a subclass of Thing, such as Fixture)[^1]. Things can be used to simulate anything from a tiny pebble to a bed to a distant mountain to another actor (or NPC = Non-Player Character) in the game, although one would often use a subclass of Thing for some of these purposes. Objects defined with the Thing class tend to be portable objects the player character can pick up and carry around. This can be changed by defining `isFixed = true` on the Thing in question, but most game code will find it more convenient to use a subclass of Thing such as Fixture to achieve this effect.

Adv3Lite also follows the fairly standard IF _containment model_ whereby some physical objects (Things) can be placed on, in, under or behind others of the appropriate type (for example, objects can be placed _in_ a Container or _on_ a Surface)[^2].




[^1]: In adv3Lite the Room class also descends from the Thing class, but we needn't worry about that for now.
[^2]: Strictly speaking, any given object can only support one kind of containment; that is, it's not possible to define an object that things can, for example, be placed both on top of and inside. It is, however, possible to simulate such multiple forms of containment by using a set of closely related objects.


