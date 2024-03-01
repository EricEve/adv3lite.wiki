# Version 1.6.2 (01-Mar-2024)

The behaviour of the DROP action has been changed to allow objects to be dropped directly from a BagOfHolding (or other containers, if game authors so wish). The new Thing property canDropContents controls whether or not a DROP command will attempt an implicit TAKE FROM on an object an actor wishes to drop, when the object is in a container (on which canDropContents is defined) held by the actor. By default, canDropContents is true on the BagOfHolding class and nil on everything else (the logic of this being that players might reasonably expect a BagOfHolding to act as a direct extension to their inventory without requiring any further inventory management busy work). Game code can, of course, define canDropContents as true on other container objects if it is desired to extend this behaviour to them as well.

To facilitate this new behaviour, the handling of the DROP action now employs a new [objCarried](https://github.com/EricEve/adv3lite/wiki/Change-Log/actres.htm#preconds) PreCondition.
---
The definition of gVerifyIobj has been changed so that it evaluates to a new dummy failVerifyObj if gTentativeIobj[] is an empty list, thereby preventing potential runtime errors if an attempt is made to evaluate gTentativeIobj in this situation. A similar change has been made to gVerifyDobj. The new failVerifyObj is defined to fail all actions at the verify stage as being inaccessible, so should never be used as a valid object choice for any command.
---
The Thing class now defines allowImplicitSay = nil in order to avoid warnings that might otherwise arise when compiling without the file actor.t present (which might occur, for example, when using adv3Liter).
---
The Room class now defined smellSize = large and soundSize = large, which gives better results if the player enters a command to smell or listen to the current location (e.g. SMELL DINING ROOM).
---
The order of events in Actor.travelVia() has been tweaked so the departure message is displayed just before the travel takes place instead of just after. This ensures that the direction-specifc departure message is shown instead of the generic one, as previously.
---
There is now a new [DSDoor](https://github.com/EricEve/adv3lite/wiki/Change-Log/door.htm#dsdoor) (double-sided door) class which allows a straightforward door to be implemented as a single object instead of having to define each side of the door as a separate Door object. While this to some extent duplicates the function of the the [SymDoor](https://github.com/EricEve/adv3lite/extensions/docs/symconn.htm#symdoor) class defined in the symconn extension, the DSDoor class allows simpler doors to be implemented without needing to include the symconn extension, the full functionality of which game authors may not always want.
---
A runtime error could occur if a command such as PUT PEN was issued near the start of the game, before any previous commands had selected an indirect object. The change to the definition of gVerifyIobj is one of a series of tweaks designed to fix this bug, the other main one being a small tweak to Parser.selectObjs() to prevent it trying to disambiguate unnecessarily.
---
Several problems with Attachables (and related classes) have been sorted out, and the Attachable family of classes streamlined. The code for attaching and detaching is now defined on SimpleAttachable in such a way that it can be inherited by the other Attachable classes. The attachedTo property should now be regarded as read-only. With one exceeption, there should be no change to the way these classes behave, except that they should now behave more reliably.

POSSIBLE RISK OF INCOMPATIBILITY. The one exception is that if a SimpleAttachable starts out attached to another object, then the object to which it starts out attached should be defined on its initiallyAttachedTo property instead of the attachedTo property as previously. (This is to facilitate greater consistency in the implementation elsewhere).
---
The disambiguation prompt now enumerates the options the player can choose from, e.g. "Which coin do you mean? (1) The gold coin on the table, , (2) The gold coin on the floor, or (3) The silver coin?", to allow playes to select one of the options by simply typing the appropriate number. Currently, this works with a list of up to 12 options, on the assumption that a player should never normally be presented with a diambiguation list even that long.

If this new behaviour is not desired it can be disabled by setting libGlobal.enumerateDisambigOptions to nil. It can also be toggled on and off under player control using the command TOGGLE DISAMBIGUATION ENUMERATION which can be abbreviated to TOGGLE DISAMBIG ENUM or just DISAMBIG ENUM.
---
Added a chapter on Library [Macros](https://github.com/EricEve/adv3lite/wiki/Change-Log/macros.htm) to this manual.
---
The spelling oƒ the Thing property canGoThroughMe has been corrected (from the previously mis-spelled canGoThrougMe).
---
The spelling oƒ defaultSayResponse has been corrected in dobjFor(SayTo) in actor.t.
---
The spelling of appliesto on ownerDistinguisher has been corrected to appliesTo.
---
Corrected typo in the postures.t extension that prevented it from compiling.
---
Corrected multiple mispellings of "explicit" as "explict", most notably in the response to a TERSE command (but elsewhere only in comments in the code).
---
Corrected cannotThrowToMsg to refer to the iobj (the object thrown to) rather than the dobj (the object being thrown).
---
Bug fixed that caused a run-time error when issuing commands to NPCs.
---
Bugs fixed that could cause a run-time error with a TAKE FROM command. Other aspects of verification on the dobj of a TAKE FROM command have also been tweaked to take into account situations where there may be more than one plausible indirect objects.
---
Fixed a several other meessages for TIActions that could cause run-time errors if they referenced the iobj before it had been fully resolved.
---

# Version 1.6.1  12-March-2023

The default value of **ParseErrorQuestion.priority** has been changed to true. This means that player input in response to a parser query will be understood as a response to that query before being interpreted as a new command (if the latter is possible). So, for example, if the parser responds to X WALL, which 'Which do you mean, the east wall or the west wall?', the response EAST will be taken as meaning the player meant to refer to the east wall rather than being interpreted as a GO EAST command (as it previously would have been).

---
The okaySetMsg property has been moved from the Settable class to the Thing class, and is now used On Thing in place of the DMsg() previously used to report the effect of setting something to somethinq. This ensures that overriding okaySetMsg should consistently behave as expected.

---
All the occurrences of gDobj and gIobj within verify routines have been replaced with gVerifyDobj and gVerifyIobj (respectively). This should help guard against any further run-time error bugs of the kind noted below in relation to locks and keys (that is, run-time errors resulting from attempts by verify routines to reference gDobj or gIobj before the parser has determined what their values are).

---
The new Action property **failedActionCountsAsTurn** allows game code to optionally make actions that fail at the verify stage not count as a turn (so that no further turn processing takes place).

---
There is now a new **EventListItem** extension, which allows the definition of items in EventLists that can be used conditionally, a little like AgendaItems.

---
The library module extras.t now defines a **MinorItem** class (based on work by Joey Cramsey) which can be used to define unobtrusive items that should only be mentioned in response to LOOK or WHATEVER ALL under certain circumstances (such as being directly in the outermost room, the actor's location, or the player character's inventory).

---
The **SensoryEmanation** class has been changed so that SensoryEmanations are by default hidden from actions applied to ALL that are not relevant to the kind of SensoryEmanation involved (in other words, a SensoryEmanation will not respond to FOO ALL unless FOO is either EXAMINE or whichever is appropriate of SMELL or LISTEN TO). Hopefully, this is a minor improvement (avoiding unnecessary clutter in respose to FOO ALL commands) that will not cause any problematic issues with backward compatibility, but any games that wish to reinstate the old behaviour can do so by overriding the hideFromAll(action) method on the SensoryEmanation class.

---
The header file advlite.h now defines the constant ADV3LITE_H (previously it instead defined ADV3_H).In theory this could allow game code to detect whether the game is written using adv3Lite or adv3 (which defines the constant ADV3_H in its header file(. This may, however, be of limited use since the constant is only defined for source files which in any case include the appropriate header file.

---
The Room class now defines a new **noScriptAfterListen** property which, if true (the default) prevents the room's roomDaemon()method calling the room's doScript() method on the same turn as an intransitive LISTEN command. The purpose of this is to prevent the clash that might otherwise occur between the output of a LISTEN command and an atmospheric message describing a sound, thereby avoiding output like:

```
>LISTEN
You hear nothing out of the ordinary.
You hear the hoot of a distant owl.
```
---
The Action class now has an **isConversational** property that can be used to test whether an action is conversational. This is defined as true on all the conversational actions such as TalkTo, AskAbout, TellAbout and so on.

---
The statuslineExitLister.showListEmpty() method now uses BMsg(status line noexits, '<i>None</i>' instead of just '<i>None</i>' to display an empty list of exits in the status line. This makes it easier to customize what's shown by using a CustomMessages object, which may, for example, be useful in situations where there is a way of moving from the current location but not by using the usual direction commands. Note that the other types of exit lister already use BMsg or DMsg for this purpose.

---
According to the manual, the actor's current room should be included in the list of objects whose smellDesc or listenDesc is displayed in response to an intransitive SMELL or LISTEN command, but this wasn't happening. This has now been fixed so that the room is included in the list of objects, making it easier to associate an atmospheric smell or noise to a location.

---
Fixed bugs that could caused run-time errors when trying to unlock a door while holding the wrong key.

---
Fixed bug that could cause a run-time error or inappropriate messge with tryng to unlock a door without the right key (by changing cannotUnlockWithMsg from incorrectly referencing the direct object to correctly referencing the indirect object of the command).

---
Fixed bug that could upset subject-verb agreement in a string of verbs following the use of the {s/?ed} parameter substitution. Also added a new {aac} parameter substition (devised by Joey "Jess" Cramsey) as a workaround for any similar problems that might occur.

---
Fixed bug that prevented the names of responding objects to be listed in respond to a LISTEN TO command applied to multiple objects.

---
Fixed bug in askMissingObject() that could cause run-time errors by resetting objects to nil at the wrong point. This might manifest, for example, when issuing a LOCK command without specifying a key.

---


# Version 1.6 12-December-2022

The Thing class now defines a new **checkRemove(obj)** which can be used to allow the Thing in question to object to the removal of obj. This is intended to be called at the check stage of action handling, so that checkRemove(obj) can prevent the removal of obj simply by displaying a message. Currently, the library only calls checkRemove(obj) from the check stage of the TAKE action (which covers most cases where an object is likely to be removed from a container, including commands that would result in an implicit TAKE). Game code may, however, wish to call checkRemove() from the check stage of other actions, depending on how they are implemented, if they could result in the removal of an object from its container without the actor taking the object. In some cases it may be easier to use the checkReach(actor) method to do this, especially where what is being modelled is the inaccessibility of the object to the player character's touch.

This method was originally removed to correct a problem that had arisen with using exit or abort at the action stage of command handling, since at one point this was suppressing the output of any text from the action stage (resulting in silent failure of the command). This in turn made it appear unsafe to use notifyRemove() to prevent an object being removed from its container, since this would be called at the action stage (via actionMoveInto()). With luck, this should no longer be a problem, so it should be safe to use notifyRemove() and prevent the removal with exit. Using checkRemove() provides an alternative if its needed, or where it seems more logical to halt the action at the check stage before it gets going at the action stage.

---
The library now defines a **noHalt()** function which can be used in check methods to allow an action to proceed even if the check method needs to display some text.

---
The Special class now invalidates the cached list of active Specials (Special.allActive_) each time its first() method is called. This ensures that the list of active Specials is recalculated every time the Q object is queried, which is useful if Specials become active or inactive during the course of the game. If this behaviour is not wanted, it can be switched off by setting Q.dynamicSpecials to nil.

---
The library now defines four new macros: gVerifyDobj, gVerifyIobj, gTentativeDobjIn(lst) and gTentativeIobjIn(lst). These are principally for use in verify routines of TIActions which want to depend on the identity of the other object (for example, of the direct object when the action handling is being written on the indirect object) before the other object has been resolved (so that, gDobj, for example, may still be nil,leading to possible run-time errors). gVerifyDobj, gVerifyIobj evaluate to gDobj and gIobj respectively if gDobj/gIobj is not nil, and to the first object in the list of tentative direct/indirect objects (gTentativeDobj[1]/gTentativeIobj[1)) otherwise. gTentativeDobjIn(lst) and gTentativeIobjIn(lst) return true if lst contains any items in common with gTentativeDobj or gTentativeIobj respectively.

---
The library now defines INVENTORY TALL and INVENTORY WIDE commands to switch between inventory listing formats (along with a lister to show the inventory in the tall, columnar format as an alternative to the existing wide, sentence-style one).

---
The VerbRule for the ClimbUpWhat action has been changed to match only CLIMB UP in order to avoid clashing with commands like GO UP or WALK UP that should triggle a Travel Action instead. The VerbRules for both ClimbUpWhat and ClimbDownWhat have had the [badness] tag removed so that the commands CLIMB UP and CLIMB DOWN will either choose an appropriate direct object or ask for one. This is princiapply to prevent the parser understanding UP or DOWN as the names of the object the player wants to climb.

---
The handling of PushTravel has been substantially overhauled to make it more robust, fix some bugs, and handle the possible barriers to PushTravel in a more logical order. This should not necessitate any changes to game code, but should enable game code to behave more in the way game authors are likely to expect. A main feature of this overhaul is that any PushTravelDir commands are now converted into the appropriate action (ClimbUp, ClimbDown, or GoThrough) the appropriate TravelConnector object.

---
The library now defines a new **travelPermitted** PreCondition. This calls the beforeTravel notifications on every object in scope so that they can rule out Travel or PushTravel at the PreCondition stage before it is attempted (for example, before travel is even attempted through a closed door). It was primarily introduced as part of the overhaul of PushTravel handling but has also been added to the preconditions of travel via physical connectors such as doors, passages and stairways, and indeed on dobjFor(TravelVia) on the abstract TravelConnector class.

---
As part of the same overhaul, some substantial changes have been made to the inner workings of the UnlistedProxyConnector class. Some of these have a future overhaul of further travel handling in mind (along the same lines as for PushTravel), should this prove necessary or desirable (although I've delayed doing this completely for now on the "if it ain't broke, don't fix it" principle). But it should now be possible (though probably not necessary) to make an UnlistedProxyConnector the direct object of a GoThrough action and have it work as expected.

---
There is now a new **nonTravel(loc, direction)** function which contains the common handling of attempts to travel from loc in a direction that does not lead to at TravelConnector (e.g. where a direction property points to a string or method). This is used in the library as part of the new implementation of both PushTravel and Travel, and probably isn't directly useful for game code. There is also a new objOfKind(obj, cls) function which returns true if obj is indeed an object and that object is ofKind(cls) and nil otherwise. It was introduced to help with testing whether a direction property points to a TravelConnector when it might not even point to an object, but may have other uses in game code when the data type of a given value at run-time is uncertain.

---
The Actor class now has a physicalTopicObjs property containing a list of topic entry topic objects (by default [hitTopicObj, kissTopicObj, touchTopicObj]) for which an actor's noResponse message should not be invoked. This is to prevent actions like KISS MARY or HIT FRED being treated as conversational when a noResponse property is defined and to allow user code to extend the range of such non-conversational topic types, for example if game code wants to define a HugTopic to respond to a HUG command.

---
The English-specific LMentionable properties possAdj and possNoun (which determine the possessive forms of object names used by library messages) have been tweaked to provide better defaults for plural nouns. The previous handling simply added apostrophe-S to the theName property of the object in question, which could result in output like, "You now have the clerks's attention." The new behaviour now adds apostrophe-S to singular nouns or plurals that's don't end in S (such as men and women) but only an apostrophe to plurals that do end in S. This is defined in the new LMentionable property possEnding which can be overriden by game code to deal with exceptions (you could, for example, define possEnding on an npc called Moses to be just an apostrophe).

---
There has been a substantial overhaul of how implicit SAY commands are handled. The previous behaviour was that the parser would interpret any command not otherwise understood as something the player wants to say to the NPC the player character is currently in conversation with (assuming a conversation is currently in progress). This might well be the appropriate behaviour in a game that makes substantial use of SayTopics, but might be quite inappropriate (and potentially confusing to players) in a game that makes little or no use of SayTopics. The default behaviour is now that the parser will only understand otherwise unparseable input as an implicit SAY command if the current interlocutor (the NPC the player character is currently in conversation with) has SayTopics defined on the corresponding Actor object or its current ActorState. Moreover, several methods and properties are now available on the Actor class to tweak this behaviour as game authors wish. 

---
The way the library handles (implicit or explicit) SAY commands when there is no matching SayTopic (or DefaultSayTopic) has also been tweaked to make it clearer to the player how their command has been understood (which is particularly important when SAY is implicit, that is, when the player's input has been interpreted as something the player character shoud say to the current interlocutor even when SAY is not explicitly included in the command. The default behaviour is now to echo the player's input back as something the player char has said, followed by the Actor's noResponse message, for example '"I like carrots," you say. / The pink rabbit does not respond.' While this may not look very elegant, it at least makes it clear to the player how the parser has interpreted their input, which could otherwise be a bit mysterious in the case of an implicit SAY. Game code can modify this behaviour either by overriding the defaultSayResponse property on the Actor class or object (to customize the entire message) or the pcDefaultSayQuip property (which defines the first part of this response reporting what the player character supposedly just said).

Note, however, that this behaviour (defined on the Actor) may be defeated by the presence a DefaultAnyTopic or DefaultConversationTopic, both of which may be triggered by a SAY command. This problem can be circumvented either by using a DefaultAnyNonSayTopic or DefaultNonSayTopic instead, or by including a DefaultSayTopic (which, if its topicResponse is not overriden, will now display its actor's defaultSayResponse, thus producing the same effect.

---
The default value of Parser.autoSpell has been changed from true to (gPlayerChar.currentInterlocutor == nil). This is because the spelling corrector can often appear inappropriately intrusive in conversational contexts, so not attempting spelling corrections during an ongoing conversation seems to give better results. Game code can easily override the value of Parser.autoSpell to true or nil or some other expression if that better suits game author preference.

---
If calling the moveInto() method on a Thing results in its changing location, its wornBy property is automatically set to nil (since it is then no longer being worn by its previous container)

---
The Quit action now uses the yesOrNo() method to ask players to confirm that they wish to quit, rather than looking for a response beginning with 'y', which is applicable only in English.

---
The new **ProxyActor** class can be used to continue the definition of a complex actor over more than one source file. Minor changes have also been made to the ActorState and AgendaItem classes to work with ProxyActor. Set the location property of a ProxyActor to the Actor object it is standing in for, and you can then locate everything in the ProxyActor just as you would in the original Actor.

---
The DefaultAgendaTopic class has been slightly tweaked so that a DefaultAgendaTopic is only active when there are any AgendaItems ready to execute. Previously it would be active if there were any AgendaItems in the DefaultAgendaTopic's agendaList at all, regardless of whether they might be executed.

---
The outermostVisibleParent() and outermostParent properties of Room are now defined as self (rather than nil, as previously). This avoids run-time errors that could otherwise occur in attempting to construct a scope list for a Room.

---
It is now possible to define a list of exceptions that a DefaultTopic will not match (allowing fallthrough to handling these topics elsewhere).

---
The library now defines a **Player** class that can be used to define the player character (although the previous way of doing so still works perfectly well). This makes very little practical difference but is provided for game authors who feel that defining the player character as a Thing with various properties that also have to be defined looks needlessly complex.

---
Previously, an active FollowAgendaItem prevented the running of a script on the current ActorState, even when no following was taking place (so that the FollowAgendaItem appeared not to be doing anything). This potentially frustrated the triggering of an event list defined on the ActorState to make an actor seem more lively while travel was not taking place. This has now been changed so that if an ActorState defines an event list (and combines a Script class in its definition) that event list will now be triggered even if there is an active FollowAgendaItem, provided that no following or conversation is taking place on the turn in question. Game authors also have the option to define an event list on the FollowAgendaItem instead (by mixing it in with a Script class), in which case the FollowAgendaItem's event list will take precedence over any defines on the ActorState.

---
The Region class now defines a new **regionDaemon()** method that's called each turn on all the regions in which the player character is currently located.

---
Displaying the description of a Room now sets its examined property to true (as well as its visited property, as previously). This means that examined and visited nearly always mean the same thing, but there is one exception: when the player character enters a dark room for which recognizableInDark is true, it will considered as visited but not examined.

---
The Room class now defines a **roomFirstDesc** property, which, if used (i.e., not left as nil), will be used the first time a Room is described in place of its desc property, the desc property being used thereafter. If roomFirstDesc is not defined then the desc property will also be used the first time the room has been described.

---
The usePreParser in the English-language newbie.t file previously intercepted any command beginning USE with a message saying this was too vague and suggesting the player try something more specific, but this could get in the way of a USE command defined in game code that actually wants it. The usePreparser now checks whether the game defines an action called Use and only intervenes if there is no Use action defined in game code.

---
TAction now defines a reportFailureAfterSuccess property. If this is set to true, then on any command that acts on multiple direct objects, any messages that report failure at the check stage will be displayed after any messages that report successful attempts. This may give better results when, for example, a TAKE ALL command results in the player character trying to pick up more objects than the PC can carry. For now, the default value of reportFailureAfterSuccess is nil, both for backwards compatibility and because this feature is somewhat experimental; there may be situations in which it doesn't produce desirable results. Game code can, of course, override this property either on the TAction class or on individual Actions.

---
The **SymConn** extension has been significantly enhanced to make it easier to define connections that are two-way (using only single doors, passages and the like) but not necessarily strictly symmetrical. The extension also adds new SymStairway and SymPathPassageclasses, as well as number of properties and methods to facilitate varying the description of SymConnectors from either side.

---
The library now provides a new **Brightness** extension which can be used to model different lighting levels. This is based on, but not identical to, the implementation of different levels of lighting in the adv3 library and is intended to supply what was previously the lack of any implementation of this feature in adv3Lite.

---
The library previously defined the objHeld precondition for iobjFor(LockWith) and iobjFor(UnlockWith) on Key but no preconditions for these actions on Thing. Thing now defines the touchObj precondition for the iobj of these two actions.

---
The library previously defined the objHeld precondition for the dobj on the various ThrowXXX actions and the GiveTo action. It now defines the objHeld precondition for these actions in addition.

---
The incorrect comma at the end of the "Shipboard directions have no meaning here" message in Doer has been replaced with a full stop.

---
Tweaked the order in which the verify routine for locking or unlocking an indirectLockable object rules out failed attempts to do so, so that it reports that the object is already locked when attempting to lock it or unlocked when attempting to unlock it rather than displaying the message saying that the object is locked/unlocked by some other means.

---
There is now a **<.unreveal key>** tag which reverses the effect of a <.reveal key> tag, along with a gUnrevealed(key) macro that undoes the effect of gRevealed(key). This is primarily intended for use outside conversational contexts where game authors want to use the revealed/unrevealed mechanism as a covenient way to set and unset flags.

---
It is now possible to control the order in which rooms in a SenseRegion have their contents listed/described in response to an intransitive LOOK, LISTEN or SMELL command by using either the room's listOrder property, or, for finer-grained control, its **remoteRoomListOrder(pov)** (based on a suggestion posted on intfiction.org by Joey "Jess" Cramsey).

---
The TravelConnector class now maintains a list of actors, vehicles and push-travelers that have traversed the TravelConnector over the course of the game. This list is stored in the new **traversedBy** property, which can be queried by the new **hasBeenTraversedBy(actor)** method. The common case of testing whether the TravelConnector has been traversed by the player character can be carried out by simply querying the **traversed** property.

---
Fixed bug that caused spurious implicit action reports when trying to go through a locked door (with a GO THROUGH DOOR command).

---
Fixed bug that prevented proper execution of Daemons and added facility to allow a Daemon to be created with an interval of zero, which causes it to he executed on the same turn and then every turn thereafter.

---
Fixed bug that could make an actor get out of a vehicle before travelling to a new location (instead of travelling in/on the vehicle). Note, however, that this fix does not change what happens in response to commands like ENTER that might trigger travel but are not themselves travel commands; in such cases the actor will still leave the vehicle (since this is probably the most sensible default). If you want to change this behaviour for a particular vehicle (say a bike that can be ridden into a wood in response to ENTER WOOD) the simplest way to accomplish it is almost certainly via a **Doer**.

---
Fixed bug that could cause a crash if the TEST debugging command was used with a very long list of commands.

---
Fixed bug that could cause a run-time error when directing a command to an ambiguous actor (or object), such as "glove, hello" when there are two gloves in scope.

---
Fixed bug that could cause a run-time error when the parser tries to lock or unlock something with a key that doesn't fit (caused by the direct object not yet having been definitively identified when the verify routine was run on the indirect object).

---
Fixed bug that could cause nothing to be displayed when the parser should be asking for a missing (usually indirect) object.

---
Fixed bug in the VerbRule for the Cut action (from which the missingQ was missing).

---
Fixed bug that could cause a run-time error when attempting to attach one object to another (this could occur in the verify method on the iobj when the dobj had not yet been determined). At the same time replaced a couple of instances of += with appendUnique() for adding at item to a list of attached objects to ensure greater protection against unintentional duplication.

---
Fixed (hopefully!) an obscure bug that could result in a game not reporting anything when the player character opens an openable container from the inside.

---
Fixed bug that prevented the display of an implicit action report, such as "(first taking the doodah)" if the main action failed at the check stage.

---
Changed the English language grammar for the implicit TELL ABOUT command to avoid the parser misinterpreting commands of the form TELL HER ABOUT FOO (for which the parser was misinterpreting HER as a possessive and replying with contextually inappropriate statements such as "Martha doesn't appear to have any about foo.")