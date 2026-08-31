# Version 2.2.3 (31-August-2026)

Added a second way of defining topics that should not be matched by a DefaultTopic by defining the topic's isCommonTopic property as either true or a list of ActorStates. If it's true then the topic won't be matched at all by the DefaultTopic. If it's a list of ActorStates then it won't be matched by any DefaultTopic in any of those ActorStates. This allows the TopicEntries relating to those topics to be defined directly under the Actor (or in a TopicGroup under the Actor) and made available to all or to selected ActorStates.

---
Added the facility to choose between three suggestion styles when listing suggested topics of conversation. This allows game authors more control over how lists of topic suggestions should introduced and the absence of current suggestions described according to the needs of their game. The three possibilities are suggestionStyleExhaustive (the way it was before this update), suggestionStyleOpen (which suggests there may be more topics available than those listed) and suggestionStyleAuto (the new default, which switches between the other two according to context, using the open style when there are, in fact, other available topics the player could try). If you want to keep the old, 'exhaustive' style you can do so by setting conversationSuggestionLister.conversationStyle to suggestionStyleExhaustive.

---
Added a new requiresTouching(obj) method to TAction and IAction to determine whether carrying out the action on obj as either direct object or indirect object (in the case of a TIAction) would require the player to be able to touch obj. This might typically be used in a beforeAction() or afterAction() method along the lines of:

```
+ agathaWatchingState: ActorState
     specialDesc = "Aunt Agatha is watching you closely. ";
     beforeAction()
     {
         if(delicateVase is in (gDobj, gIobj) && gAction.requiresTouching(delicateVase))
         {
            "<q>Please don't touch that vase; it's very delicate!</q> Aunt Agatha cries. ";
            exit;
         }         
     }
;     
```

Added two new Thing properties isSoundproof and isSmellproof which now control whether actors can hear and smell through closed containers. These properties don't do anything you can't do with canHearIn, canHearOut, canSmellIn and canSmellOut, whose values now partly depend on these two new properties, but they remove the need to override both canHearIn and canHearOut or both canSmellIn and canSmellOut to control whether a particular closed container is permeable to sound or smell. It also brings the handling of sound and smell more in line with that of sight. By default, isSoundproof is nil and isSmellproof is true, since this preserves the previous default values of the canSmell/HearIn/Out properties. This change should also have no effect on existing code that has overridden any of the canSmell/HearIn/Out properties (except, of course, that the new isSoundproof and isSmellproof properties will not have any effect where canSmell/HearIn/Out has been overridden). The principal reason why isSoundproof and isSmellproof work the other way round from isTransparent is that it is hard to come up with neat terms meaning 'transparent to sound/smell'.

---
It's now also possible to define length and maxLength properties on a Thing where bulk alone may be insufficient to model realistically what can fit in what. If both A.length and B.maxLength are non-nil, then A.length must not exceed B.maxLength if A is to fit into B. By default length is nil and maxLength is set to the value of length so that existing code won't be affeccted and games that don't want to use this feature can safely ignore it.

---
Tweaked the way TopicEntry.getBestMatch() selects the TopicEntry that matches what the player entered. This involved commenting out a couple of lines that seemed to be eliminating possible matches too soon on the basis of name length. The matching seems to work better without the commented out lines but they'll be left commented out rather than deleted for now in case removing them turns up other problems (though it seems less likely than not that it will).

---
Changed the way the TAKE command is handled when it is used on an indefinite collection of objects referred to by a plural, for example, TAKE DOCUMENTS. In this situation the Take action now uses its execGroup() method to handle the situation more elegantly when the player doesn't have room to hold all the objects in question. Any single items that are individually too big to hold are removed from the list of objects to be taken and reported on separately. The remaining list is then sorted in ascending order of bulk. The execGroup() method then works out which of these can be held before the actor runs out of room to hold. The result is that the player is first told which items the actor picks up and then which the actor doesn't have any room left to hold, which is rather neater than what came before when the failure messages preceded the list of items taken. Note that this does not happen if the actor is carrying a BagOfHolding since it would defeat the operation of the BagOfHolding. If for any reason you don't like this new handling, you can disable it by setting Take.advancedGroupHandling to nil.

A corresponding but rather simpler change has been made to DROP. Here the effect is to avoid the reporting of the failure to drop various objects the player wasn't holding in the first place, so that, for example, DROP DOCUMENTS now only applies to documents the player is currently holding. If the command DROP Xs is issued when the player isn't holding any Xs the game with now respond with "You aren't holding any". Once again, ff for any reason you don't like this new behaviour, you can disable it by setting Drop.advancedGroupHandling to nil.

---
Tweaked the use of the unhides property on Action. The purpose of this property is to prevent the isHidden property preventing obects from matching their vocab when hidden for actions (such as PURLOIN) for which unhides is true. In addition to true, unhides can now be set to the role (e.g., IndirectObject) to which it should apply (if it doesn't apply to all the roles for that action). This is intended for actions in which the role in question (most usually the IndirectObject) applies to a topic rather than directly to a physical object (e.g. in ASK FRED ABOUT BETTY, Betty functions as a topic, not an object that needs to be physically present for the action to take place). The unhides property has now been appropriately defined on all actions (mainly conversational actions) for which one of the objects is a topic. This now avoids the problem that could occasionally occur when the player attempts to talk about something that is currently hidden (isHidden = true) but might nevertheless be known about.

---
Added a new aHrefFmt() to facilitate custom formatting of hyperlinks that execute commands when clicked.

---
The Command Help extension now makes use of this new function to allow custom formatting of the hyperlinks it displays, via overriding CmdMenu.hlinkFormat to a string in the format 'openingText|closingText', e.g. '<b><u><FONT COLOR=GREEN>|</FONT></u></b>'.

---
POSSIBLE COMPATIBILITY ISSUE. Fixed an inadvertent libary change that erroneously added a second parameter to the TravelConnector method explainTravelBarrier(). The manual states that it should be explainTravelBarrier(traveler), and this is what it has now been changed back to. If, however, there is any user code that has extensively used explainTravelBarrier(traveler, connector), as on the TravelerBarrier class (and as in the erroneous change to TravelConnector), compatibility can be maintained by overriding TravelConnector.explainTBParams to 2.

---
Bug fixed which caused a two-turn delay on the showing of ExtraHints. The ExtraHint mechanism now uses a PromptDaemon instead of an ordinary Daemon so that, if desired, ExtraHints can be displayed as soon as they're wanted.

---
Fixed a couple of errors in the DefineTIVerb() and DefineTVerbS() macros.

---
Fixed a bug in the calling of activateState(actor, oldState), in which oldState was being passed as the new ActorState, instead of the previous ActorState, as intended.

---
Fixed a bug that could cause the duplicate listing of a suggested topic when the TopicEntry matches a matchPattern (regex), particularly when the TopicEntry had an active AltTopic.
Fixed a bug in the Collective extension in which referring to a Collective object as 'them' failed to be recognized as a collective match (matching the Collective rather than one of the objects it's meant to be a Collective for).

---
Fixed a Doer bug that could cause a runtime error from a RemapCmd.

---
Fixed some typo bugs in actor.t and pathfind.t that would have prevented pathfinding working properly in the event of encountering a locked door or remapping of some actions.

---
Removed a specialized ActorTopicEntry template for use with Facts that was masking out a more commonly used template, causing ActorTopicEntries matching a list of topics not to be matched.

---
Fixed a couple of typos (unwanted extra spaces) in the explanations of the enumerating and hyperlinking options for suggested topic listings.

---
Fixed a bug in the sayNoDestination() method of TravelConnector that could cause a run-time error.

---
Fixed formatting bug in the Command Help extension that wasn't inserting a space between the second word of a two-word suggested action name and the noun it was meant to act on, e.g. CLIMB DOWNLADDER instead of CLIMB DOWN LADDER.

---
Fixed a couple of notification messages (for turning off disambig enums and tips) that used duplicate message IDs.

---

# Version 2.2.2 (08-December-2025)

The VERSION command can now be abbreviated to VER.

---
It is now possible to track the room location history of a Thing. This is probably most useful on Actors but can be used on any Thing. To track a Thing's room location history set its locationHistoryLength to a number greater than zero (the default is nil. The method getLocationHistory can be used to retrieve a list containing the most recent rooms in which the Thing has been located, with the Thing's current Room at the end of the list. The method getPreviousLocation returns the previous room in which the Thing was located. If you want to track an object's location (i.e. its immediate container) rather than its Room, you can set its trackRoomsOnly property to nil. For finer control still, you can override the trackedLocation property.

---
Thanks to work by Mitchell Mlinar, the functionality of the TEST command has now been substantially enchanced, not least to incorporate assertion-based testing. This now supports the following features:

* Ability to define a set of commands to run in order.
* Ability to set up a test with the player in a specific location and specific objects in their possession.
* Ability to restore the game to the game state it was prior to the test running.
* Ability to effectively restart the game prior to the test running.
* Ability to actually test the outcome of commands such as location of the player, location of objects and even what messages were sent to the console; these will all start with the phrase assertXXX. An assertXXX will succeed or fail.
* When running a test, have it fail when an assertXXX fails.
* When running all tests, ability to STOP testing when a test fails.
* When running all tests (the norm), collect the results from the tests and give a brief summary report.

---
A number of Actor-related Templates have been added or amended to allow the location of ActorStates, TopicGroups (and hence ConvNodes), TopicEntries, and AgendaItems to be defined through the template. This is principally for the benefit of users who don't like the + notation, but may also be of use for splitting complex Actors over more than one file.

This now allows definitions such as:

```
jane: Actor 'Jane;pretty;woman;her' @lane
    "She's quite pretty. "   
;

janeState: ActorState  @jane "Jane is standing here, smiling at you. "
    'She\'s smiling at you. '    
     isInitState = true
;

janeGroup: TopicGroup @janeState
;

AskTopic ->janeGroup @jane
    "<q>I'm fine, thanks.</q>"    
;

AskTopic ->janeGroup @tWeather
    "<q>It's not too bad, is it?</q>"   
;
```

For ActorState, TopicGroup (and hence ConvNode), and AgendaItem templates the location is defined with the @ notation. Since this already has another meaning for TopicEntry, the TopicEntry template uses -> instead. For each of these templates, if the location property is defined through the template, it must come first.

---
Ending or Starting one Scene can now trigger the starting or ending of another (that depends on the starting or ending of the first) on the same turn. Previously this did not happen (or at least did not happen reliably). If you wish to restore the previous behaviour, you can do by setting sceneManager.sameTurnTrigger to nil.

---
Added new {name obj} and {name subj obj} message substitution parameters that can be used to output obj's name property (without articles). This can be used, for example, to create messages such as '{He dobj} look{s/ed} like a perfectly ordinary {name dobj}. '

---
Added a new UnlistedTravelConnector class, which can be used for travel connections you don't want to show up in a lst of exits. It's principally for use with the new ulExit(dest) macro which can be used to set up an unlisted connection along the lines of:

```
insideBuilding: IndoorRoom 'Inside the Building'
    "{I} {am} inside the building, a well house for a large spring. "     
    out = atEndOfRoad
    west asExit(out)     
    xyzzy ulExit(inDebrisRoom)
 ;
```
Assuming we had defined xyzzy as a custom direction, this would make the XYZZY command transport the player character to inDebrisRoom.

To add a travel message to this definition, we could use the ulMsgExit(dest, msg) macro, like so:

```
    xyzzy ulMsgExit(inDebrisRoom, "{I am} translated in the twinkling of an eye. ")
```

To extend the same convenience to adding a travelDesc to an ordinary TravelConnectors we can now use the tcMsg(dest, msg) macro, which can be used like so:

```
    out tcMsg(atEndOfRoad, "{I} step{s/ed} outside. ")
```

---
Previously, if a Room's direction property was defined as a method (or expression), the library ignored the return value from that method or expression. Now, however, if such a method or expression evaluates to a viable TravelConnector the game will attempt travel via that connector, allowing us to write, for example:

```
 hall: Room 'Hall'
    north = magicRing.isIn(gActor) ? magicRoom : kitchen
    ...
 ;
 ```

There may be occasional cases where this won't do everything needed and where we may be better off defining a TravelConnector with a variable destination, especially if we really need the full functionality of a TravelConnector, but this shortcut may often prove convenient and should normally work well enough. If it doesn't. you can used the new VarDest mix-class introduced immediately below.

---
There is now a VarDest mix-in class to aid with the definition of TravelConnectors that have variable destinations. To use it, place VarDest first in the class list and use the calcDest method to define the TravelConnector's destination, for example:

```
 hall: Room 'Hall'
    north: VarDest, TravelConnector
    { 
       calcDest = magicRing.isIn(gActor) ? magicRoom : kitchen
    }
    ...
 ;
 ```
This ensures that the destination is re-evaluated only once per turn, which is essential if re-evaluating it might result in different results (for example, because it includes an element of randomization), and might be beneficial if recalculting the destination would be complex or time-consuming. In the example above neither is the case, so that we could just define the destination property directly and dispense with VarDest and calcDest. It would, however, be necessary to retain them if we instead defined something like:

```
 hall: Room 'Hall'
    north: VarDest, TravelConnector
    { 
       calcDest = rand(100) < 30 ? magicRoom : kitchen
    }
    ...
 ;
```

---
Previously, if travel was carried out via a TravelConnector whose destination evaluated to nil, the actor (often the playerCharacter) would be moved into nil, which almost certainly isn't what's wanted. Now a TravelConnector with a nil destination will be treated as if it wasn't there (so it won't be mentioned in an exitLister and travel won't be attempted, just as if the corresponding direction property had been defined as nil). This allows us to write code like:

```
hall: Room 'Hall'
    north: TravelConnector
    { 
       destination = magicRing.isIn(gActor) ? magicRoom : nil
    }
    ...
 ;
``` 
And have the connection appear to be present only if the player character is carrying the magic ring.

This is almost certainly the better behaviour, but if you want to restore the previous behaviour you can do so by defining nilBlocksTravel = nil either on the TravelConnector class or on one or more individual TravelConnectors.

---
There is now a SpecialTravelAction class which can be used to define special, non-directional travel actions which work in conjunction with non-directional travel properties on Rooms. For example, we can now define:

```
DefSpecialTravel(Xyzzy, &xyzzy, 'xyzzy') darkTravelAllowed = true;
DefSpecialTravel(Plugh, &plugh, 'plugh') darkTravelAllowed  = true;

insideBuilding: IndoorRoom 'Inside the Building'
    "{I} {am} inside the building, a well house for a large spring. " 
    out tcMsg(atEndOfRoad, "{I} step{s/?ed} outside. ")
    west asExit(out)   
    
    xyzzy ulMsgExit(inDebrisRoom, "{I am} translated in the twinkling of an eye. ")
    plugh = atY2            
;
```
The Jump action has been modified to work as a SpecialTravelAction and a new ClimbVague SpecialTravelAction (triggered by CLIMB) added, which now allow code like:

```
lowCave: Room 'low cave' 
   "There is very little headroom here. "
   jump = "Ouch! You just banged your head on the ceiling! "
   climb = "There's nowhere to climb to here. "
   ...
;
```

---
There is now a new ProxyExit class that can be used in conjuction with SpecialTravelActions and non-directional travelk properties to define a set of Decoration objects representing generic paths, passages and the like that are notionally present in rooms that define the corresponding non-directional travel property, e.g.:

```
ProxyExit 'passage'
    "Passages are just passages. "
    exitProp = &passage
    travelAction = PassageAction
    notImportantMsg = 'You can just type PASSAGE to go through it. '
    dobjFor(GoAlong) asDobjFor(TravelVia)
    dobjFor(Follow) asDobjFor(TravelVia)
    dobjFor(ClimbDown) asDobjFor(TravelVia)
    dobjFor(ClimbUp) asDobjFor(TravelVia)
    decorationActions = inherited + [Follow, GoAlong, ClimbDown, ClimbUp]
;
```
Will place a basic passage decoration in every room that defines a passage property that will respond appropriately to ENTER PASSAGE, FOLLOW PASSAGE, GO ALONG PASSAGE, GO THROUGH PASSAGE, GO DOWN PASSAGE and GO UP PASSAGE as well as giving a suitable generic response to X PASSAGE, thereby avoiding the need to define a whole lot of individual Passage objects just to handle commands directed at any passages that might be mentioned in room descriptions.

There is also a new proxyExits extension which contains predefined ProxyExit objects for doors, passages, paths and archways along with the corresponding SpecialTravelActions.

---
There is now a new gToksInclude(tok) macro which can be used to test whether tok is in the list of tokens entered in the player's command. For example, if the player typed TAKE GREEN BUCKET, gToksInclude('green') will evaluate to 2, while gToksInclude('red') will evaluate to nil.

---
It is now possible to use Short Form Verb Definitions to abbreviate the definition of new Actions and their associated VerbRules by using the new macros DefineIVerb(), DefineTVerb() and DefineTIVerb(). For example, instead of having to define:

```
VerbRule(Foo)
   'foo' singleDobj
   : VerbProduction
   action = Foo
   verbPhrase - 'foo/fooing (what)'  
   missingQ = 'what do you want to foo'
;

DefineTAction(Foo)
;
```
We can now just define:

```
DefineTVerb(Foo, 'foo' singleDobj, 'foo', 'fooing');
```

Which expands to exactly the same code, but with a good deal less typing. DefineIVerb(name, grem, inf, partc) can be used ro define an IAction and its associated VerbRule together, DefineTVerb(name, grem, inf, partc) a TAction and its associated VerbRule, and DefineTIVerb(name, grem, inf, partc, prep) a TIAction and its associated VerbRule. In each case name is the name of the Action and the VerbRule tag, gram is the grammar (e.g. 'foo' singleDobj) that matches the action, inf the infinitive form to be used in the verbPhrase (e.g. 'foo'), partc the participle form (e.g. 'fooing') and prep the preposition used in a TIAction (e.g., 'with' in a FooWith action).

---
In the MultiLoc moveIntoAdd(loc) and moveInto(loc) method, the loc parameter may now be supplied as a list of objects (Things, Rooms or Regions) as well as a single object.

---
The English specific part of the library defines a Doer that translates REMOVE X to TAKE X unless X is wearable in ehich case REMOVE is treated as DOFF X. The new English library Thing property separateRemove can be set to true if you want to bypass this Doer and define separate Remove handling on one or more Things.

---
The new Thing property contentsSublisted can now be used to determine whether an object's contents should be parenthically sublisted, for example 'a blue box (in which is an orange pen and a ripe banana)' when that object (in this example, the blue box) appears in a list.

---
Again with thanks to Mitch Mlinar, there is now a new RemapCmd class which allows game authors to remap (or reinterpret) player input into any desired command under author-defined conditions. It functions partway between a StringPreParser and Doer (at a rough approximation, it provides a Doer-like interface to an operation akin to that of a StringPreParser).

---
There is now a new library version called Adv3LitePlus which incorporates the full adv3Lite library plus most of the extensions. This may be useful for people who want to explore everything Adv3Lite can do or who are planning a complicated project needing many extended features, in either case without having to add in lots of extensions manually.

---
There are now three Room properties, noExits, listExits(lst, cnt) and listStatusExits(lst, cnt) that can be used to customize the way exits are shown in the statusline exit lister.

---
There's now a second template for SpecialVerb allowing properties to be defined in two different orders, so that the following two definitions are precisely equivalent:

```
SpecialVerb 'ring' 'push' @doorbell;
```
Can now also be:
```
SpecialVerb 'ring' @doorbell 'push';
```
This avoids the need to remember which is the correct order, epecially for users who may find the second order more intuitive than the first.

---
There also some new Templates for Passage, Stairways and Door, which allow a variety of placements for the -> element, which denotes the destination of a Passage or Stairway or the otherSide of a Door. Note that these are not for use with the double sided versions.

---
Previously, a DSConn's (DSPassage, DSDoor or the like) room1 and room2 properties both had to be defined as top-level rooms. That requirement has now been relaxed so that such double-sided connectors can instead be located in other objects, such as an Enterable to which they provide the way in. This may be particularly useful where the Enterable object may be moved around in the course of play (typically because it represente the exterior of a vehicle whose interior is implemented as one or more top level rooms).

---
Previously, messages defined in a CustomMessage objects could not change the list of numbered parameters from that used in the base BMsg() or DMsg(). In other words, if the original message was something DMsg(my message, '{I} put {1} in {2}, gDobj.theName, gIobj.theName), any variant defined in a CustomMessages object could use only the same arguments, in this case gDobj.theName and gIobj.theName, for its own positional substitutions (with {1} or {2}), a restriction that might be particularly inconvenient for translators. It is now possible to get round this restriction with CustomMessage definitions like:

```
CustomMessages
    [
        Msg(doorway desc, ['A doorway in {1} is like any other. ', {:gRoom.theName}])        
    ]
;
```
Which will cause the {1} parameter to be replaced by the name of the player character's current room. Note, however, how we have to define this vie an anonymous function. The following would compile and run but would not do what we probably wanted:

```
CustomMessages
    [
        Msg(doorway desc, ['A doorway in {1} is like any other. ', gRoom.theName])        
    ]
;
```
Which would result in {1} being always replaced with the name of the room the player character started out in, rather than their current room.

---
The function makeListStr now has an optional fourth parameter suppressStateInfo. If this is passed as true then the resulting list with exlude the state info, such as '(providining light)', from the resulting list.

---
AskConnector will now also work (with certain limitations) if its options list contains a list of Rooms. In particular, Rooms and non-Rooms may not be included in the same options list. You can, however create the appearance of including them in the same list by using ProxyRooms in the options list in place of Rooms, where ProxyRoom is a special class of Passage designed for this purpose, but also more generally useful for the handling the presence of neighbouring rooms mentioned in room descriptions.

---
There is now a new <<mention name *>> string template that can be used in conjunction with the new Thing property mentionName to facilitate customizing how an object is named in this kind of context.

---
The functionality of remap has now been enhanced, so that in addition to defining a single object to which the action is redirected, we can also define a list giving the action and objects we want the current action to be remapped to. For example we can now define:

```
fred: Actor 'Fred;;man;him' @roundroom
    "He looks just like he always does. "
    iobjFor(ThrowAt) 
    {
        remap = [GiveTo, gDobj, self]
    }   
    iobjFor(ThrowTo) 
    {
        remap = [GiveTo, gDobj, self]
    } 
    
    specialDesc = "Fred is standing in the middle of the room. "
;
```
This will cause THROW X AT FRED or THROW X TO FRED to be remapped to GIVE X TO FRED. Note that remap can also be defined as an expression or method that evaluates to/returns different objects and/or lists under different circumstances.

---
Added a new getConnectorTo(dest) method to the Room class. This returns the travel connector by which one needs to travel from the Room to reach dest, assuming dest is a neighbouring Room. If no such connector exists, the method returns nil.

---
The Passage, PathPassage, Door, StairwayUp and StairwayDown classes now define location = lexicalParent. This is to facilitate the defining of physical travel connectors of these classes as anonymous nested objects on room direction properties, for example:

```
hall: Room 'You are in the hall. A passage leads north. "
   north: Passage 'passage' -> kitchen "The pasage leads north. " {}
:  
``` 
This could be done in user code, of course, by defining `location = lexicalParent` on each such anonymous nested travel connector object, but it is all too easy to forget to do this (leading to potentially obscure bugs) and in any cases defining this on the class may save game authors quite a bit of typing if they want to define many passage, stairway and/or door objects in this way.

Note that this doesn't affect the DS (double-sided) versions of such objects, since these all use MultiLoc's definition of location. It also shouldn't affect any single-sided doors, passages or doorways defined as separate named objects, since user code should in any case define its own definition of the location of such objects.

---
Fixed minor quirk in the preinitialization of Doors which could result in unncessary warnings about some Doors lacking an otherSide (when the game was compiled for debugging). The library automatically fixes this when one Door defines an otherSide and the other doesn't, so the warnings were spurious (but occurred when the Door without an otherSide was preinitialised before the one with).

---
Fixed a minor bug that could prevent adv3Liter games from compiling (or compiling without warnings).

---
Fixed bug that caused a run-time error when doInstead(Go, someDir) is called from a Doer.

---
Fixed bug in adv3Liter where the conversationManager wasn't being added to the output stream at preinit (meaning the <.reveal> and <.unreveal> tags weren't working in adv3Liter and adv3Litest).

---
Fixed bug in advLiter where the file menucon.t was missing from the adv3Liter library, with the result that menus wouldn't work.

---
Fixed bug in UnlistedProxyConnector that allowed travel through the connector the proxy was for when that connector was not apparent (in other words, asExit(foo) was allowing travel to go ahead even when the isConnectorApparent property of the TravelConnector defined on foo evaluated to nil).

---
Fixed bug with the default lockability of a DSDoor. According to the manual this should be lockableWithKey on anything that defines a non-nil keyList property, but it was instead defaulting to notLockable regardless. This has now been corrected.
Fixed bug that made the actor get of a vehicle they were meant to be travelling in before travel takes place.

---
Fixed bug in TIAAction extension which caused a compiler error (through referring to an OutputFilter that no longer exists).

---
Fixed bug that could cause an error at preinit due to a sequencing problem in the initializationn of pronouns.

---
Fixed bug that could cause a runtime error when anynomous functions are used in the definition of Custommessages.

---
Fixed bug that could cause a runtime error in the calculation of the location of a MultiLoc at the start of the game

---
Fixed bug (or maybe just design quirk?) that could result in an object's disambigName not being used (as one might expect it to be) in a disambiguation question. This could occur when the objects' names were different (e.g. 'black rod' and 'marked rod') but both could match the same noun phrase input by the player (e.g. 'black rod' where 'black' was included in the vocab of the marked rod).

---
Fixed bug with the keyList property on DSDoor (which simply wasn't working). The fix makes DSDoor use Thing's preinitThing method and removes the preinitThing override on MultiLoc.

---
Fixed bug (or at least, undesirable feature) by which defining location = lexicalParent on a nested object did not result in the nested object being placed in its lexicalParent's contents list (so it did not appear to be present in its location).

---


# Version 2.2.1 (13-Jun-2025)

Added a scriptedTravelTo(dest) method to the Actor class to send an NPC on a path to a predetermined destination or along a defined route.

---
Game code can now define a sayBlockActor property on a NodeEndCheck or ConvNode object. This works the same way as the other sayBlockXXX properties, but can be used to stop an NPC for ending the conversation for reasons of its own, such as leaving the location to continue scripted travel.

---
The previously redundant Thing listWith property can now be used to assign items to one or more ListGroups so that they can be grouped together in any listing of miscellaneous items (for a room description, contents listing or inventory listing).

---
The explicit EXITS command now lists known destinations along with the directions that lead to them. If you'd rather the destinations weren't displayed you can override explicitExitList.showDestNames to nil.

---
The Scene class now defines a preAction(lst) method that can be used in the case as the similarly named property on Actor. but which is only called on currently active Scenes. This may be useful, for example, when implementing Scenes in which the player character is tied up or otherwise incapacitated, to rule out all but a handful of actions before the Doer phase.

---
The Scene class also now defines an isActive property for use an as read-only synonym of isHappening. This is to allow game code that inadvertently uses isActive to test whether a Scene is currently happening (on analogy with the isActive property of various other adv3Lite objects) to work as expected.---
There is now a new ConsultTopic Suggestions extension which allows game code to generate a list of suggested topics that can be looked up in a Consultable.

---
The VerbRule for the Read command now only allows a single direct object (READ RED BOOK but not READ BOOKS). This change was prompted by potential problems caused for the new ConsultTopic Suggestions extension by allowing READ to take multiple directed objects, but it also seems a better default to allow the player (character) to read only one thing at a time. Game code that wants to restore the previous behaviour can do so by including the following:


```
modify VerbRule(Read)`
    `'read' multiDobj`
    `:`
;
```

---
Added two new message subsitution parameters, {there} and {therepl} for use in sentences or clauses that begin with 'there'; for example, "{There}{\'s} no one {here}, and {therepl} {is} no people {here}.<.p>"; would expand to "There's no one here, and there are no people here" in the present tense and "There was no one there and there were no people there" in the past tense.

---
The lookdir extension now defines a new Room method introLookDirDesc(dir), which can be used to customize the text preceeding the output of a lookDirDesc defined on a TravelConnector.

---
The Doff Action now defines getAll() such that DOFF ALL will now apply only to items being worn by the actor.

---
The endConversation() method on the Actor class now resets the list of enumerated topics. This avoids the list being carried over into situations where it's no longer appropriate (so that entering a number won't trigger a converational command directed at an actor the player character is no longer talking to).

---
The adv3Lite documentation now includes the TADS 3 and HTML TADS change logs for ease of reference for adv3Lite users. These can be accessed via the adv3Lite version of the System Manual.

---
Fixed problem with the announcement of the parser's choice of Consultable in response to an incomplete LOOK UP command (e.g., LOOK UP CARROTS) so that it now reads '(in the whatever') instead of just '(the whatever)'.

---
Fixed a number of issues to do with the interaction of travel and postures (largely only relevant when using the postures.t extension).

---
Fixed a run-time error that could occur when directly displaying a list, e.g., "<<[1,2,3]>>".

---
Fixed a run-time error that could result from listing suggested topics before the first command is entered.

---
Fixed bug that was suppressing the use of the typographicalOutputFilter.

---
Fixed minor UnlistedProxyConnector bug so that an UnlistedProxyConnector's getApparentDestination() method now returns the same value as the connector it's a proxy for.

---
Fixed bugs that could cause run-time errors in the describeView() method in the LookDir extension.

---
Fixes bug that could cause spurious disambiguation prompts when an object has more than two SubComponents.

---
Fixed typo in VerbRule(ConsultAboutVague).

---


# Version 2.2 (01-Mar-2025)

Added a StringPreParser to strip out any punctuation from the start of a command line (where it is unlikely to be valid). This prevents the run-time errors that might result from entering a command such as ,I.

---
Added a facility to treat duplicate direct objects as a single direct object. For example, if there is a 'tools' object which has both 'hammer' and 'knife' in its vocab, the command TAKE HAMMER AND KNIFE will only attempt to take the tools object once. This behaviour can be controlled by the `combineDuplicateObjects` properties of both the action in question and the object in question, which must both be true (as they are by default) for this suppression of duplicates to take place.

---
Examining an Actor (including the player character) now appends a listing of the actor's inventory, since it seems reasonable that this is something that would be noticed, and there might otherwise be no way in which the player might become aware of what NPCs are wearing or carrying. If the Actor being examined is not the player character, only the first-level contents will be listed (for example, if Sheila is carrying a bag, X SHEILA will report Sheila as carrying the bag but won't list the contents of the bag). This seems the most reasonable default in most cases. To suppress these inventory listings when an actor is examined, you can change contentsListedInExamine to nil, either on the Actor class or on individual actors.

There are now **ExpHelloTopic** and **ExpByeTopic** classes, which can be used to define responses to explicit hellos and goodbyes only.These can be used in place of HelloTopic and ByeTopic in situations when you want an actor to respond to an explicit HELLO or BYE but you don't want greeting protocols to be triggered by other converational commands or other ways of ending a conversation, such as simply walking away.

---
Previously, NodeEndCheck objects could be quite laborious to define, especially if more than a few are needed. Game code can now use or more of the new `sayBlockXXX` properties (`sayBlockBye`, `sayBlockLeave` and/or `sayBlockBoredom`) on a NodeEndCheck or a ConvNode object to define it more economically. The new property `nodeContinuationMsg` can similarly be defined on a ConvNode to display a node continuation message (as if defined on the topicResponse of a nodeContinuationTopic).

By this means game authors can get the functionality of NodeEndCheck or nodeContinuationTopic objects by defining properties/methods on the ConvNode but without explicitly having to define these additional objects (instead, the library will create them for you). A few more complex cases may still need NodeEndCheck or nodeContinuationTopic objects to be defined explicitly, and some game authors may prefer to define them explicitly when implementing responses involving Eventlists, especially substantial ones.

---
Added a `DefaultConvstayTopic` for use in conversation nodes. This automatically adds <.convstay> tags. It also prevents KISS, FEEL and ATTACK commands causing accidental break-out from a conversation node. As an alternative to defining one of these objects explicitly, you can define a convstayMsg on the ConvNode and have the ConvNode create a corresponding DefaultConvstayTopic for you (and move your `convstayMsg` to the topicResponse of that new DefaultConvstayTopic).

---
Three new macros, NCT, NEC and DCT can be used to abbreviate NodeContinuationTopic, NodeEndCheck and DefaultConvstayTopic respectively. These are provided for the convenience of game authors defining several or many ConvNodes to reduce the amount of typing involved, although some game authors may prefer the readability of the full names here.

---
There is now an `initiateConversation(state, str)` method defined on Actor, ActorState and AgendaItem (the latter two just call the Actor method). This first triggers any ActorHelloTopic defined on the Actor's current ActorState (or on the Actor), then changes the ActorState to state (unless state is nil), and then outputs str (via a call to actorSay()). Additionally, actorSay() is now defined on ActorState as well as Actor and AgendaItem.

---
Actor now defines its `checkAttackMsg` property as nil (instead of setting it to cannotAttackMsg, inherited from Thing, as previously). The previous behaviour was liable to prove confusing to game authors who might otherwise wonder why HIT SOMEONE was being ruled out and why HitTopics weren't working as expected.

---
There is now a third format for inventory listing, called HYBRID, which players can activate by using the command INVENTORY HYBRID or INV HYBRID or I HYBRID. This describes what the player character is wearing in sentence format and then lists what the player character is carrying in TALL (columnar) format, e.g.:
```
You are wearing a funny hat and a dark cloak.

You are carrying:
    a banana
    a square box
        a blue marble
        a red marble
    a long black stick
```

---
The MenuLongTopicItem template has been amended to allow the menuContents field in the template to be defined as a double-quoted string as well as a single-quoted string.

---
There is now a new Thing property `contentsVisibleFrom(pov)` which game code can use to determine whether an object's contents are visible from a remote location. This can be used, for example, to model a box lying on the ground, whose contents would probably not be visible from a distance.

---
Added a Custom Banner extension (to facilitate dividing the display into multiple windows). This is identical to the existing adv3 extension of the same name with a couple of minor tweaks to make it work with adv3Lite.

---
Added a Thought Suggestions extension. This changes the behaviour of the THINK command so that it displays a list of suggested topics the player can THINK ABOUT (just as the TOPICS command displays a list of suggested conversational topics). The commands HYPER SUGGS and ENUM SUGGS will affect the list of suggested Thoughts in the same way as for conversational topics (respectively hyperlinking and numbering the suggestions).

---
There is now a new framework for handling directional looking, in other words, that is commands in the form LOOK _DIR_, such as LOOK NORTH. Previously these were treated as equivalent to X _DIR,_ which meant an object was described if its vocab happened to contain a direction name (e.g. 'north fence'), but would otherwise result in the unhelpful message "You can't see any _dir_ here" (e.g., "You can't see any north here"). The library now defines a new LookDir action that handles directional looking commands if no object with vocab matching a direction is in scope, and responds with "There's no need to look in any particular direction in this game", unless the command is LOOK IN, in which case the player will be asked, "What do you want to look in?" The rationale is that discouraging players from issuing directional looking commands to which appropriate responses may have been only patchily implemented is better than confronting them with messages like "You can't see any northeast here", while also relieving game authors of the responsibility of defining responses to a whole load of directional looking commands that may add little or nothing to their game.

For more elaborate handling of directional looking commands, there is now also a new LookDir extension, which can be used to customize the response to LOOK _DIR_ without the need to resort to creating lots of objects with vocab containing direction names. The extension can also partly automate the responses to LOOK _DIR_ by constructing a response based on what's attached to the corresponding direction property in the current location (for example, if the east property points to a red door, LOOK EAST will tell a player that a red door lies that way).

---
The DirState State has been tweaked to make all the direction names it might match weak tokens, so that commands referencing direction names alone (e.g., X NORTH) won't match on the direction name alone. This was done to facilitate the implementation of directional looking but is probably a worthwhile change in any case (previously X NORTH or LOOK NORTH would have caused the door or other connector to the north to be described even if the game author hadn't explicitly named it as the north door, which could be potentially confusing).

---
The methods `display()`, `displayAlt()` and `checkDisplay()` have been moved from Thing to Object, thus making them available on Topic as well as Thing. This is principally to facilitate the THINK ABOUT changes below, but can now be used on any custom or object.

Note that this creates a potential, if unlikely, clash with the display() method defined on the MenuItem class. To mitigate this potential problem, MenuItem.display() will now call BaseObject's version of display(prop) if it's called with a parameter. The new BaseObject class, from which MenuItem now inheritss, is defined simply as object to facilitate this (the compiler won't allow inherited Object or inherited TadsObject so this allows us to call inherited BaseObject(prop) instead).

This means that it's safe to use a statement like `display(&someOtherMethod)` within, say, the menuContents() meethod of a MenuItem, although it would highly unwise to call display() in this context.

---
A Thing or a Topic may now defined a **thinkDesc** property. This will be used in response to a THINK ABOUT command if either (1) the game does not define a ThoughtManager object or (2)) the game does define a ThoughtManager object, there is a DefaultThought defined under the ThoughtManager, and no other Thought defined under the ThoughtManager matches the THINK ABOUT command. Note however, that defining a thinkDesc will not cause the relevant Thing or Topic to be listed by the new Thought Suggestions extension, which needs to work from Thought objects.

---
A couple of enhancements have been made to the handling of the THINK command. The display of the default response has now been separated out into a new `sayDefaultThoughtMsg()` and the new ruleBook property can be used to point to a RuleBook that provides different responses to THINK according to circumstances (to make use of this feature, the Rules extension must be included in your project). As an alternative to overriding the ruleBook property you can use the new ThinkRules class defined in the rules.t extension.

---
There is now an additional template for use with the Rules extension: Rule template @location? "follow";. This is intended to save typing when defining Rules that simply output text.

---
The Distant class now defines its `checkReach(actor)` method to display its notImportantMsg (thereby blocking touching it). This is not strictly necessary, since touching a Distant is aready excluded, but it seems more logical. It also means that that testing obj.canReach(d), where d is a Distant object, now correctly returns nil.

---
The Scenery class now has a `getObj(name)` method to retrieve the associated decoration object (if any) whose name is _name_.

---
Hitherto, if you used 'sp#act' to trigger a SpecialAction the command could only match a single direct object at a time (e.g., CROSS THE ROAD but not CROSS THE ROAD AND THE BRIDGE). If you want a SpecialAction that can apply to multiple direct objects (e.g. WATER THE CABBAGE AND THE LETTUCE) you can now do so by using 'sp#acts' in place of 'sp#act'.

---
Added a new fc() method to the Object class that facilitates the execution of a piece of code in an embedded expression without the need to define a separate method for it; e.g. * `"<<cf({:myProp++})>>"`. With thanks to John Ziegler's TADBits post.

---
Added an `unObject` property to Unthing (again with thanks to John Ziegler's TADBits post), which can be used to point to the object the Unthing is standing in for when it's no longer present. The Unthing will then automatically take its name and vocab from it unObject. E.g.,

```
Unthing 
   unObject = sparrow
   notHereMsg = 'The bird has flown. '
;
```

With the aid of new new (additional) Unthing template, this can be written:

```
Unthing @sparrow   
   'The bird has flown. '
; 
```

Note that if we define the unObject property on an Unthing, we should not define its vocab property.

---
The Thing class now has a `canTouch(obj)` method which simply returns the value of `canReach(obj)`. Game code should continue to use canReach(), but canTouch() is supplied since some game authors (not least those froming from adv3) might suppose that this is correct name for the method.

---
The Mentionable class now has a **usedPluralToken() **method that can be used to determine whether the player used any plural nouns (annotated in the vocab property with [pn]) in referring to the object in question. This is intended for use on ambiguously plural objects where game authors wish to vary the grammatical number of the response message according to whether the player referred to the object with a singular or a plural noun.

---
The PlugAttachable class now has a `reportPlugAsAttach` property which controls whether or not attaching dobj (the direct object, on which this property is defined) to iobj (the indirect object) is reported as plugging dobj into iobj (the default, which is also the existing behaviour) or as attaching the dobj to the iobj (which game authors may prefer under some circumstances).

---
There is now an **asExitListed() **macro that does exactly the same as `asExit()` except that the exit it's defined on is also included in any list of exits. This is provided for cases in which you've defined a TravelConnector on one direction property and then want to use precisely the same TravelConnector on another while making it appear to be a different exit.

---
TravelConnector now has a new `getApparentDestination(origin)` for use by the exit lister. Normally this just returns the value of getDestination(origin), but game code can override it to return some other value, typically nil, to make it appear that an exit leads in an unvisited direction when in fact it simply leads back to the same location, or is part of a maze, or in some other situation where the game author might want to make a visited exit appear unvisited.

---
Examining a Room from a remote location now results in the display of its `remoteDesc(pov)`, which is now defined on Room to be its desc by default. Game code can override remoteDest(pov) on rooms within a SenseRegion to provide a more appropriate descriptoin of a Room as viewed from a remote location. (Previously examining a Room caused it to be looked around from within regardless of whether the actor looking at it was in the Room or not).

---
The Dynamic Region extension now defines a new **DynamicSenseRegion** class which combines the functionality of SenseRegion and DynamicRegion. Previously the documentation of this extension advised game authors to achieve this by defining objects as DynamicRegion, SenseRegion, but this does't in fact work. The new DynamicSenseRegion class takes care of some additional housekeeping to ensure that sensory connections are properly adjusted when the kist of rooms it contains is adjusted.

---
The new Thing property `useInteriorDesc` can now be used to force nested room object (such as Booth or Platform) to use its own interiorDesc property rather than that of its enclosing room (in reponse to a LOOK command) even when the actor can see out to the enclosing room (when normally the enclosing room's interiorDesc would be used).

---
Thing now has a `miscListSuffix` property and `getMiscListSuffix(pov)` method, which can be used to customize the suffix (the piece of text that comes at the end) of a miscellaneous item listing in a room description (miscellaneous items are those - normally portable - items that are located directly in the room). The default suffix is just 'here' (as in "You see a black bag, a old stick, and a red ball here."). These additions make it easier to change the 'here' to something more descriptive (such as 'lying on the ground') or more appropriate (such as 'out in the garden' when the items directly in the garden Room are being listed from the perspective of an actor in a greenhouse implemented as a Booth).

---
The Thing property `remoteObjInName(pov)` has been moved from senseRegion.t to thing.t and is now used by the standard lookContentsLister. This is to allow game code to customize how containers of objects located in other objects, particular nested room objects, are shown in room descriptions. For example, if a shelf is fixed inside a greenhouse implemented as a Booth in a garden room, you might want the items resting on the shelf to be listed as being 'on the shelf' when the player character is inside the greenhouse but 'on the shelf in the greenhouse' otherwise, which you could now achieve by defining the shelf's remoteObjInName method as `remoteObjInName(pov) { return pov.isIn(location) ? objInName : objInName + ' ' + location.objInName; }`.

---
The Thing class now has `allowReachIn(obj)` and `autoGetInToReach` properties, corresponding to the existing `allowReachOut(obj)` and `autoGetOutToReach`. The new properties allow game authors to define what happens when an actor outside a nested room attempts to reach an object located inside that nested room.

---
The new `actorOutOfSubNested` PreCondition has been added to the GetOff and GetOutOf actions to ensure that an actor is out of any enclosed nested rooms before exiting the enclosing nested room (for example, that the actor is out of a Booth situated on a Platform before getting off the Platform).

---
There has been a substantial reworking of `QDefaults.reachProblemCheck(a, b)` and some associated ReachProblem classes in support of the above two changes and to improve the flow of related implicit actions. This is almost entirely behind the scenes from the perspective of game authors, but in addition to ensuring the `allowReachIn/Out(obj)` and `autoGetIn/OutToReach` properties work as they should, it also results in a small change to the handling of attempts to reach an object inside a closed openable transparent container. In previous versions of adv3Lite this would have resulted in a TAKE WIDGET command being met with "You can't reach the widget through the whatever." Now, however, the library will first attempt an implicit action to open the whatever and will allow the main action to go ahead if attempting to open the container renders its contents accessible to the actor.

Previously the **touchObj** PreCondition made no attempt to remedy the situation if the object in question could not be reached. ReachProblemBlocker has now been changed so that if the object that needs to be reached is inside a closed openable container, an attempt will be made to open the container to allow the action to proceed (for this to take place the container in question would also need to be transparent or else the target object wouldn't be in scope).

---
The ActorTopicEntry class now has a **mayAddSubtopics** propety, which can be used to determine which message to use when its subtopics have all had their curiosity satisified. When mayAddSubtopics is nil (the default), the message is now "You have no more to discuss on that topic." This may be misleading if more subtopics could become available later, in which case you could override `mayAddSubtopics` to true on the master topic, which would change the previous message to "You have nothing to discuss on that topic just now."

---
The **askMissingObject() **function now has an optional third parameter: `askMissingObject(action, role, findBest = true)`. If findBest is true, the function attempts to find the best matching object for action in role and only prompts the player to supply one if it can't find a best match (this is the existing behaviour). If findBest is nil then the player will be prompted to supply the missing object regardless, which may sometimes be preferable (as in the change to TravelConnector noted immediately below). There is now an addition set of macros to use `askMissingObj()` with a nil findBest: `askForDobjX(action)`, `askForIobjX(action)`, and `askForAobjX(action)` (you can think of the X as indicating eXplicit).

---
There is now a new **AskConnector** class which defines an options property for use when travelling in a given direction could lead more than one way (e.g., because there's more than one door or passage to the east). If the options property is defined, then instead of carrying out travel directly, the AskConnector will list the options available and ask the player to choose. Once the player has chosen the AskConnector will then execute the action defined on its travelAction property (which defaults to TravelVia) on whichever object the player chose. Player Character pathfinding should work seemlessly through AskConnectors, and where a GOTO/CONTINUE command takes the player character through an AskConnector the player will not be asked which option to choose (the AskConnector should automatically choose the one leading to the desired destination in this case).

---
There is now a new gameMain option property **briefGoTo**. This is similar to `fastGoTo`, which removes the need for players to use the CONTINUE command at each step along the way following a GO TO command, but also suppresses the room descriptions of the intervening rooms along the way. Game authors can set the initial values of fastGoTo or briefGoTo but these can also be set and unset by players using the new GOTO MODE command (GOTO MODE FAST, GOTO MODE BRIEF or GOTO MODE CONTINUE).

A potential problem with the brief and fast GOTO modes is that they can bypass many of the side-effects of travel. So, for example, a journey that would have taken three turns using GOTO/CONTINUE or directional commands would take only a single turn in fast or brief mode. This in turn would impact the working of any active Fuses and Daemons along with eny other turn-related event code. It would also bypass most of the beforeAction and afterAction processing of objects encountered along the way, so that, for example, an object whose beforeAction() might have interrupted the player character's travel or triggered some other important interaction along the way could simply be ignored if past in fast or brief mode. To guard agains this the library sets `Continue.turnPerStep` to true. This advances of the turn count along each step of the way along with the execution of other before action and after action processing. There may be a slight BACKWARD INCOMPATIBILITY here, but game authors who prefer the previous behaviour can change Continue.turnsPerStep to nil.

---
As a minor tweak to pathfinding, the verify logical rank of a Room for a GO TO command is now 120, so that the parser will prefer a room to a similarly-named object, e.g., the study to the study door.

---
Using LOOK IN or SEARCH on an Enterable is now treated as equivalent to ENTERing it. This is surely preferable to the previous behaviour, which resulted in LOOK IN WHATEVER (when WHATEVER is an Enterable) generating the reply 'You find nothing of interest in the whatever', without the player character taking any action to find out what lies within.

---
The Room method `getConnector(prop)` can now take a Direction (e.g. northDir) object as its argument as well as a direction property (e.g. &north);

---
Added a `decimalStr()` function that allows an integer value to be displayed as a value including a decimal point, e.g., `decimalStr(123`) = '1.23" and `decimalStr(-1234,1)` = '-123.4'. This may be useful, for example, in handling monetary values without needing to use BigNumbers.

---
Added a `showPreformatted(lst)` to facilitate the display of preformatted text (such as ASCII diagrams).

---
Added a template for the CustomMessages class.

---
Game code can now use the embedded expression `<<the list of lst>>` to display a list of every item in lst using its theName.

---
In addition to using `<q>...</q> `to output smart quotes that alternate between double and single typographical quote marks, you can now also use `<sq>...</sq>` and/or `<dq>...</dq>` to force the output of single or double typographical quote marks respectively.

---
Made a few minor tweaks (new dispenserName and exhaustedName properties) to the DispensingCollective class in the Collective collection to better handle certain complex situations.

---
The debugging EVAL command now uses `Compiler.compile()` rather than `Compiler.eval()`. The functionality is unchanged, but this change to the code circumvents problems that have reported with Compiler.eval() in FrobTADS.

---
The documentation now includes a set of example games illustrating verious aspects of the library in both adv3Lite and sdv3 (the same games in each, allowing implementations in the two libraries to be compared.

---
The _TADS 3 System Manual_ and _TADS 3 Technical Manual_ are now included in the adv3Lite documentation. This should make it easier for game authors to access them offline and for future adv3Lite documentation updates to link into the System Manual and Technical Manual. The Technical Manual supplied here has been adapted for use with adv3Lite.

---
The SubComponent class has been reworked to make it function more reliably when a SubComponent is an enterable container (usually a Booth). This fixes problems concerning which object (the SubComponent or the Thing it's standing in for) the parser takes the player to be referring to whem the player character is inside the containing SubComponent. It also allows SubComponents to be defined as separate objects should game authors so wish (with thanks to Daniel Fox Franke for providing the code for the fix).

---
Added `containerInteriorVisible` and `containerInteriorAccessible` preconditions for use with the LOOK IN and PUT IN commands respectively. These behaves exactly the same as containerOpen except that no attempt is made to open the container if it is transparent or the actor is inside it (in the first case) or just if the actor is inside it (in the second).

---
Added two new methods to TadsObject, `copyMethod(obj, prop, newProp?)` and `moveMethod(obj, prop, newProp?)`, which copy or move a property or method (prop) from the self object to obj renaming it as newProp on obj if the newProp parameter is supplied. This was added to facilitate the changed to ConvNode noted above, but may have wider application.

---
Added `vPhrase()` methods to the TAction and TIAction classes to facilitate the customizing of implicit action reports.

---
Added capability to handle (parts of) TIActions with **Multimethods.** You enable multimethod handling on a TIAction using the MMTIA(actioname) macro. e.g. MMTIA(PutIn) and then you can write multimethods like:

```
   verifyPutIn(Thing dobj, Container iobj, tvo) //tvo is a macro that must be present to allow use of illogical() etc.
   {
      ...
   }
   
   checkPutIn(Platform dobj, Container iobj)
   {
     ...
   }
   
   actionPutIn(grenade dobj, handbag iobj)
   {
      ...
   }
```

(Multimethods work with objects as well as classes as type specifiers).

The code written in such multimethods runs in addition to the normal handling in the dobjFor() and iobjFor() blocks unless the action-handling multimethods use the macro skip.

---
You can now set `openStatusReportable` on an openable container to `UsePronoun` to have examining it report "It's open and contains..." rather than "The whatever is open and contains..." Since this introduction to listing an open container's contents immediately follows its ordinary description, using the pronoun here may often read better.

---
The Tips system available in adv3 has now been added to adv3Lite. This is a little similar to Extra Hints but works differently and is aimed at giving general advice about using IF commands rather than specific nudges for specific games.

---
There have been several tweaks to the handling of TOUCH and FEEL. The first change is that feelDesc now works as expected on an Actor; previously you needed to customise an Actor's touchResponseMsg to get the response to touching or feeling an Actor when there were no available TouchTopics. Now the library uses feelDesc instead, which by default takes its value from touchResponseMsg so that code that has overridden touchResponseMsg should still work as expected.

Second, TOUCH and FEEL are now separate actions, although they both continue to do exactly the same thing by default(so existing code should not be affected). Thing simply defines dobjFor(Touch) asDobjFor(Feel), which game authors can change by overriding dobjFor(Touch) to do something different if they so wish.

If you only want to separate the responses to TOUCH and FEEL at the action stage, you can define touchDesc on those objects for which you want a separate response to TOUCH.

To accommodate these changes the macro that used to convert touchDesc into feelDesc has been removed from the library, on the assumptions that game authors who want do define their own version of dobjFor(Touch) may well wish to use a touchDesc property for the purpose.

---
Message substitution parameters for verb forms (e.g. {is} or force{s/d}} can now be followed by an exclamation mark (e.g. {is!} or force{s/d!}} to prevent them from switching tense with the rest of the game, which may be useful if, for example, the substitution occurs in the context of quoted speech. For a fuller explanation, see the article on Writing a Game in the Past Tense in the Technical Manual)

---
It is now possible to define Actors (and indeed any Thing) as being **gender-neutral**, either by setting their `isGenderNeutral` property to true or by putting `'them!' `in the pronouns section of the vocab property (the exclamation mark is used to distinguish the plural 'them' from the gender-neutral 'them'). This allows game authors to write texts with message substitution parameters like "{The subj ali} {is} standing here. {He ali} {is} currently staring out through the window. " which will expand to "Ali is standing here. They are currently staring out through the window. "

---
Some changes have been made to both TravelAction and TravelConnector to better handle situations when an actor needs to be in a particular location (on a chair, say) to reach a particular exit (such as a hatch high up one wall). TravelerConnectors (such as a Door or DSDoor representing the high-up hatch) can now define a `stagingLocations` property; if this property is defined on a TravelConnector the traveler must be in one of them before traversing the connector will be allowed. This feature is explained more fully in the article on Using Nested Rooms as Staging Locations in the Technical Manual.

---
TravelConnector now conversely defines an `exitLocation(dest)` method. This allows game code to specify a nested room within dest that someone travelling via the TravelConnector ends up in or on upon entering dest. If exitLocation(dest) returns something that isn't in the destination room, it will simply be ignored.

---
Some enhancements have been made to the Postures extension, mainly to ensure that an actor is standing before attempting travel.

---
illogicalAlready() has been given a slightly higher logical rank than illogicalNow () (45 as opposed to 40). This distinguishes the two where before they were effectively synonymous. Something that's illogicalAlready wouldn't be such a bad fit to a command, since it suggests that the action is in principle an appropriate one for the object (e.g. opening a door make sense it principle, it's not a possible action if the door is already open).

---
The plain-vanilla `sayActorArriving(fromLoc)` method has been enhanced so that, if it can, it now mentions which direction the actor has just arrived from, e.g. "Bob arrives from the north" rather than the previous "Bob arrives in the area." To facilitate this a new arrivalName property (e.g., 'from the north') has been added to the Direction class.

---
Fixed (and where necessary created) a number of VerbRules to better handle incomplete commands like JUMP OVER (to avoid responses like "You see no over here").

---
Fixed bugs that prevented the contents of a closed opaque Booth from being listed when the actor was inside it.

---
Fixed commenting errors in a number of extensions that was preventing them compiling.

---
Fixed PlugAttachable bug. The commands ATTACH and DETACH are meant to behave the same as PLUG and UNPLUG when used with a PlugAttachachable, but they weren't updating the plugged/unplugged status of the object being attached/detached; this has now been fixed.

---
Fixed bug in the calculation of the Scenes turnsActive property.

---
Fixed bug in the handling of the PutUnder action.

---
Fixed a couple of lister bugs that could mark items as mentioned and seen even if they hadn't been listed.

---
Fixed error in the opposite property of northwestDir (with thanks to dfoxfranke).

---
Fixed bug that could cause a run-time error in the initialization of a MultiLocScenery object (with thanks to dfoxfranke).

---
Fixed bug in seekPreParser that changed 'look for', 'search for' and the like into 'seek' even if 'for' was the start of a longer word (seekPreParser now checks that 'for' ends at a word boundary). Previously this might, for example, have changed 'search forest' into 'seekest' or 'look forward' into 'seekward', leading to mysteriously not understood commands.

---
Fixed bug in Thing.listSubcontentsOf() that resulted in items being omitted from room descriptions if they were located in something unlisted located in something else unlisted.

---
Fixed bug in `Actor.startFollowing()` that was starting the followDaemon a turn too late (with occasional wayward effects on the description of the follower's actions),

---
Fixed bug in `Actor.followDaemon()` that caused a following actor to ignore (or appear to ignore) travel barriers. Now if a travel barrier lets the player character through but not the following actor, the following actor is left where they are and stops trying to follow the player character.

---
Fixed bug on Door that caused no message to be displayed if an implicit action was needed to open the door to allow directional travel but opening the door was given a dangerous or nonObvious verify result.

---
Fixed bug that could allow text from a NodeContinuationTopic to display just after the player ended a conversation by leaving the current interlocutor's location.

---
Fixed bug in `ScopeList.find()` that could cause a run-time error if it was called after `ScopeList.close()`.

---
Fixed bugs with canSee(a,b) method on QDefaults and QSenseRegion and canHear(a,b) and canSmell(a,b) on QSenseRegion. These principally related to not being able to see, hear or smell a Booth from inside the Booth when it was closed.

---
Fixed bug that allowed objects in remote locations to be listed even though canSee() should have excluded them, for example because a relevant canSeeOutFrom(loc) or canSeeInFrom(loc) method returned nil.

---
Fixed bug that could sometimes cause the display of a spurious additional implicit action announcement after the announcement that the implicit action had failed (e.g., "(first opening three shed doors)" after the implicit action trying to open the shed door had just failed with "The shed door is locked" when trying to ENTER am Enterable via a door).

---
Fixed bug that resulted in an Actor not being listed as present if the Actor had a current ActorState that did not define a specialDesc.

---
Corrected typo in okayPushIntoMsg.

---
Fixed bug in JumpOver that generated the response "You can hardly jump over yourself" when the actor was attempting to jumo over something else.

---
Fixed bug in preinitialization of ConvNodes (by ensuring that ActorStates are preinitialized first).

---

# Version 2.1.1 (04-Sept-2024)


Fixed an issue with the way the location of a MultiLoc is calculated when one of the locations of the MultiLoc is in a room visible from another room in the same SenseRegion and the actor is in that other room (previously this could result in the actor not being able to view the MultiLoc, even though it should have been possible).

---
The message explaining how to toggle the enumeration and/or hyperlinking of conversation topic suggestions has been tidied up into a more compressed form. It has also been changed to use the notification style tag rather than the parser style tag, since this is more consistent with how these style tags are meant to be used. The same change has been applied to a couple of other messages, such as those for turning on and off the notification of score changes.

---
The <.assume> style tag was defined in the library but not actually used. It is now used in a couple of places where its description suggests it should be appropriate, in implicit action reports and announcements of objects the parser assumed the player meant when they weren't explicitly specified, e.g., ('with the gold key').

---
An explanation of style tags has now been added to the chapter on Input and Output Issues.

---
The extraReport function now permits the expansion of style tags as well as message substitution parameters.

---
The messages confirming that pulling and pushing have taken place have been corrected by the addition of a full stop and a trailing space.---

---
Fixed issue when placing an again command on the same line as the command to be repeated, e.g., TAKE PEN. G, could cause a stack overflow (because the entire line could be reparsed, leading to an unending series of AGAIN commands being attempted). In such cases the AGAIN command is now removed from the input line before it is reparsed.---

---
Fixed bug that caused QueryTopics not to be listed in topic inventories if their names included parentheses (to indicate weak tokens); this bug was inadvertently introduced in version 2.1 in a fix related to matching regular expressions.

---
The notifyRemove() method on the Actor class has been corrected to checkRemove(). This fixes a bug that could occur when the game attempts to take an item in an the actor's possession via an implicit action.

---
Fixed bug in the objDetached precondition (brackets were missing from a foreach loop).

---

Fixed bug with enumeration of subtopics when enumeration of topic suggestions is active.

---


# Version 2.1 (03-July-2024)

The behaviour of the **MoveTo** action has be modified (with a small RISK OF AFFECTING EXISTING CODE). The previous behaviour could often prove counter-intuitive or confusing. The main purpose of the MOVE TO command was and is to allow notional relocation of objects to a particular vicinity within a room, e.g. so that the player might need to use the command MOVE CHAIR TO BOOKCASE before standing on the chair to reach the top shelf of the bookcase, in which case the chair's movedTo property becomes set to the bookcase (for game code to check). But this probably doesn't feel like the expected behaviour when the indirect object of a MOVE TO command is a container or surface. e.g. MOVE PEN TO BOX or MOVE BOOK TO SHELF, so now when the indirect object of a MOVE TO command is a container, the command will be converted to PUT IN and when it's a surface the command will be converted to PUT ON.

---
There were in any case a number of issues with the original use of MOVE TO. For one thing, if the direct object of a MOVE TO command was on, in, under or behind something it remained on, in, under or behind that thing even after it had been moved, which seems illogical, so MOVE TO now performs an implicit TAKE under such circumstances and then deposits the direct object in the location of the indirect object (e.g. MOVE BOOK TO DOOR when the book is on a shelf would result in the book being taken for the shelf and left in the outermost room, notionallly next to the door). Conversely, as things stood, the book's movedTo property would remain unchanged thereafter even if the book was picked up and carried around, which was clearly a bug; so now calling the moveInto() method on any object resets its movedTo property to nil.

---
Finally, although the MOVE TO action reports (and reported) that A had been moved to B, there was no indication of that in subsequent room listings, so now the the listing of a miscellaneous object will be followed by ' (by the whatever)' when the object's `movedTo` property is whatever. To suppress this behaviour you can set the`showMoveToInfo` property on the appropriate lister (e.g. `lookLister`) to nil.

---
There is now a new **MoveAwayFrom** action (e.g. MOVE CHAIR AWAY FROM BOOKCASE) that undoes the effect of a MoveTo action by resetting the `movedTo` property of the direct object to nil. In the event that the direct object has not been moved to the indirect object but is in, on, under, or behind the indirect object the MOVE FROM action is converted to a TAKE FROM action.

---
There have also been some minor modifications to the Immovable class. Although this class is strictly defined as referring to objects that cannot be taken, it may seem counterintuitive that they previously could be moved (e.g. MOVE HEAVY TABLE TO DOOR). On the other hand, there some objects, such as heavy trolleys, that clearly can be pushed from place to place although they can't be picked up and carried around. The `isMoveable` property of the Immovable class has therefore been redefined to be true if and only if the Immovable object can PushTravel (or PullTravel). Also, the `cannotMoveMsg` (on Thing, and hence on Immovable than inherits from Thing) has been changed to 'The whatever won't budge' instead of simply taking its value from `cannotTakeMsg`.

---
The **Scene** class now has `turnsActive` property (to indicate how many turns an active Scene has been happening).

---
The Thing class now has `altVocab` and `useAltVocabWhen` properties that can be used to change the Thing's vocab (and hence also its name) at run-time according to a user-defined condition (when what you want to do can't be handled by a State object, which is otherwise still the preferred method).

---
Facilities for hyperlinking and enumerating lists of suggested conversational topics have now been expanded. It was possible to hyperlink lists of suggested conversational topics in previous versions of adv3Lite, but no commands were available to allow players to access this option. A new HYPERLINK TOPIC SUGGESTIONS command, which can be abbreviated to HYPER SUGGS, has now been added. There is also now an option to enumerate lists of topic suggestions, allowing the player to select one simply by entering the corresponding number at the command prompt. This can be toggled on and off using the new ENUMERATE TOPIC SUGGESTIONS command, which can be abbreviated to ENUM SUGGS. By default both commands are explained to players the first time a list of topic suggestions is displayed.

---
The way the game chooses which **SpecialVerb** to use (in the event that there's more than one that matches the verb phrase entered by the player) has been enhanced to take into account how well the noun phrase entered by the player matches appropriate objects in scope. In addition, SpecialVerb now defines `tentativeDobj` and `tentativeDobjList` properties which can be tested in its when condition.

---
The **SpecialVerb** class now has a new `exclusions` property that extends the range of non-standard verbs a SpecialVerb can safely match to those that partially match verbs defined in the library (or elsewhere in game code). For example if you had previously tried to define a SpecialVerb to match PICK X when X is a flower, this would have blocked the standard PICK UP X command (meaning TAKE X). Now you can, for example, define `exclusions = ['pick up']` on such a SpecialVerb to stop it matching any command beginning with PICK UP, thereby allowing the normal meaning of PICK UP to continue to be recognised correctly.

---
The Actor/AgendaManager methods `setStat(val)`, `addToAgenda(val)` and `addToPendingAgenda(val)` now test that val is a valid parameter (i.e. that it refers to an ActorState or AgendaItem belonging to the Actor) and will issue a warning rather than going ahead to change ActorState or add an AgendaItem if val is not a valid value.

---
There is now a new Redirector method `askMissingLiteral(action, role)`, which is therefore available on Things, Doers, Actions and ActorTopicEntries but is most likely to be useful in the action section of a dobjFor(Whatever) block on a Thing or in the `execAction()` method of an IAction, where it can be used to ask for the missing literal argument to a vaguely phrased command like TURN DIAL or WRITE. The various LiteralActions and LiteralTActions defined in the library have been adapted to make use of this where appropriate, so that players will be prompted to supply the missing literal, thereby allowing the fully-specified action to go ahead.

---
There is now a new `reportPostImplicit()` macro for use in the action section of `xObjFor()` blocks, to allow one or more custom reports to be immediately appended to the implicit action reports. This is intended for situations where game authors wish to display a customized report for an action which might be performed implicitly, but where displaying the report directly via a double-quoted string (e.g. "You pick the delicate vase up very carefully") clashes with the implicit action reports. In this situation you could instead use the following coding pattern:

```
   dobjFor(Take)
   {      
      action()	  
      {
         local msg = 'You pick the delicate vase up very carefully. ';
         if(gAction.isImplicit)
            reportPostImplicit(msg);
         else
            say(msg);
			
         inherited();
      }
   }
```   
The new `actionReport()` function further allows you to abbreviate this to the following coding pattern:

```
   dobjFor(Take)
   {      
      action()	  
      {
         actionReport('You pick the delicate vase up very carefully. ');         
			
         inherited();
      }
   }
```

---   
The exitLister option now has a new pair of flag properties, `showDQSExits` and showSQSExits which control whether or not exits which are defined respectively as double-quoted strings or single-quoted strings on the direction property of a room are listed by the exit lister. Hitherto they have not been, but now the default value for `showDQSExits` is true, which is a potential SLIGHT INCOMPATIBILITY with previous versions of the library. The reason for making this change is that attempting to move in a direction defined by a double-quoted string triggers beforeTravel notifications, so it is logical to suppose that we are modelling travel that has been attempted and then aborted (like an adv3 FakeConnector), so that there would be an apparent exit in that direction. This also more clearly distinguishes the function of defining a single-quoted string on an a direction property (to state why direction that way is either impossible or not worth attempting) from that of defining a double-quoted string there (to suggest that travel is attempted but then abandoned). The previous behaviour can be restored by overriding `exitList.showDQSExits` to nil.

---
Some additional flexibility has been added to the way TopicEntries work with Facts. An optional msg parameter has been added to various TopicEntry and ActorTopicEntry methods to make it easier to customize how a Fact is articulated in the course of a conversational exchange, and a constructor has been defined on the Fact class to facilitate the addition of a couple of TopicEntry methods that allow new Facts to be created on the fly in the definition of a TopicEntry's `topicResponse`, rather than having to define the Fact separately.

---
There have been some minor enhancements to the Fact debugging commands. The LIST FACTS command now hyperlinks the names of Facts so that clinking on the name of a listed fact executes the FACT INFO command for that Fact, while the FACT INFO command now shows a bit more information about a Fact in a slightly clearer format.

---
There have been some minor tweaks to the way Facts are listed by the FactHelper class, particularly in relation to FactThought. The introductory message "You recall" has been replaced by the more neutral "It comes to mind", and where a Fact is not regarded by the player character as true, a parenthetic notice to that effect is appended to the description of the Fact.

---
There are now a couple of ways to adjust the display of Facts to changes in the circumstances of your game. The new relevant property (on the Fact class), which is true by default, can be set to nil on a Fact that's been rendered irrelevant by developments in a game (e.g. because it refers to a wish that's now been fulfilled); setting it to nil means that it will no longer be listed by the FactHelper class. The new `redescFact(tag, newdesc)` function allows you to change the desc of the Fact with name tag tag to newdesc, which again may be useful if a change in circumstances changes the way the Fact might be viewed.

---
The Fact Relations extensions no longer attempts to assign a belief value to incoming information based on its contradicting what the receiving actor already knows or believes, since this can produce unsatisfactory results (there's more than one way to resolve a contradiction and it's probably best left to game code to deal with this if it needs to).

---
Calling `actorSay(msg)` on an AgendaItem now calls `actorSay(msg)` on its associated Actor. This should make it a little more straightforward to use actorSay() in the invokeItem() method of an AgendaItem.

---
There is now a new **str()** function that does exactly the same as the intrinsic toString() function except that it also works for enums. This was introduced to allow the library to build a message string involving belief enums (rather than directly outputting an enum through `say()`) but might well have other uses in game code.

---
There is now a new `pcListedInLook` property on the Thing class, which controls whether or not the player character is listed as being in/on the Thing in a room description, e.g., "You are on the old chair. " By default this takes its value from contentsListedInLook. Previously there was no obvious way of suppressing messages of this sort.

---
The various messages for seeing nothing of interest in/under/behind/through something have been made more consistent with one another.

---
Fixed bug that prevented an actor from being kissed (and displayed a buggy message in the course of so doing).

---
Fixed bug in the Fact Relations extension that could cause a nil-object reference run-time error in the nextStep() method of an ActorTopicEntry.

---
Fixed bug where the parser might look for the owner of a Topic in response to a conversational command and then complain if it didn't find one, so that, for example, ASK BOB ABOUT HIS COUSIN might be met with "Bob doesn't appear to have any cousin" even though there was a 'his cousin' Topic for the parser to match.

---
Fixed bug that could cause runtime error in `Fact.getTargets()` if it was called before any targets had been recorded on a Fact.

---
Fixed bug that partly allowed the player character to talk to actors in another location within a SenseRegion when this was not intended. The fix involves the implementation and use of a new canTalkToObj PreCondition.

---
Fixed bugs in `VerbRule(Query)` which could lead to runtime errors.

---
Fixed bug (or maybe overzealous 'feature') that could sometimes prevent an abbreviated Query or Say command matching what the player most probebly meant when, in another context, their input might have matched a topic with a briefer name; e.g. if the player entered ASK WHEN WEDDING as an abbreviated form of ASK WHEN THE WEDDING WILL BE, this previously might not have been correctly understood if there was a separate 'wedding' topic that matched ASK ABOUT WEDDING.

---
Fixed bug whereby calling `libGlobal.setRevealed(tag, nil)` (often implicitly when the second parameter was omitted) reversed the value of `gRevealed(tag)` instead of leaving it unchanged when it was previously non-nil.

---
Fixed bug (albeit one that may rarely if ever have manifested itself in practice) whereby the `replaceVocab()` method failed to reset to their defaults the various properties (such as `isHim`, `proper `and `plural`) that are set by `initVocab()`. This would only have manifested as an issue in relatively rare cases such as where changing the vocab of an object changed its gender or number or from a proper-named object to a common-named one.

---
Fixed bug in SpecialVerb whereby SpecialVerbs may not have matched commands entered in upper case.

---
Fixed a couple of bugs to do with the matching of regular expressions in TopicEntry and SpecialTopic (with thanks to Jim Nelson for catching the errors 

---



# Version 2.0 (03-May-2024)

POSSIBLE COMPATIBILITY ISSUES: Version 2.0 of adv3Lite should be fully backwards compatible with games written in previous versions APART FROM possible name clashes caused by the introduction of new features involving new identifiers in adv3Lite version 2. Should such clashes occur, you will probably need to change the clashing identifier names in your game.

Identifier names that are affected include Fact, FactConsultTopic, FactHelper, FactThought,Mood, Stance and SpecialVerb (now class names in the library) together with some property/names that include words like 'fact', 'mood' and 'stance'. In addition likely, dubious, unlikely and untrue are now enums defined in the library. The various uses of these new identifiers are explained below.

---
Some internal changes have been made to the Actor and Player classes that should not affect existing code. The core module thing.t now defines a very basic class that is replaced by the one in actor.t. This allows the Player class to descend from Actor (which makes more sense in a game where the player character might change). It also removes the potential difficulty of some code in core modules wanting to refer to an Actor class. It is recommended that the Player class be always used to define the player character from now on (especially in new games).

---
Library preinitialization now sets the **globalParamName** of every Actor for which is is not already defined. The globalParamName is set to the name of the Actor object, for example the globalParamName of bob is set to 'bob'. This makes it a little easier for game authors to use a recognizable globalParamName in message parameter substitutions (and for library code to assume this will be available). Existing code should not be affected, since any existing globalParamNames will not be changed.

---
There has been a change to the way the library sets the identity of the initial player character on libGlobal (or rather, the addition of a failsafe way of doing this). libGlobal.playerChar() is now defined as a method which establishes the identity of the initial player character (or creates one if none can be found) and then sets itself to the player character object it finds. This means it is safe to use gPlayerChar even in situations, such as preinit, where it may not have been set yet, since in that case the first call to `gPlayerChar (i.e. libGlobal.playerChar()` will cause its value to be set.

---
The number of numbered items that can appear in an enumerated disambiguation list has been increased to twenty. This is also the effective cap, since the parser isn't designed to handle a larger number correctly (if the player enters a number higher than 20, the game may respond as if it worked, but the wrong item will be selected).

---
The Actor method **arouse(key, stat)** now has a second optional parameter stat, which defaults to true for compatibility with existing code. If stat it nil, the effect of arouse() is reversed, setting the curiosityAroused property of all ActorTopicEntries matching key to nil. A new conversation tag <.abate key> (or if you prefer <.unarouse key>) can be used to call arouse(key, nil) to reset curiosityAroused to nil on the relevant ActorTopicEntries in the same way. This is for use in situations where the player character's attention has changed to a different topic or set of topic but the PC's curiosity has not been satisfied (because the player might want to return to further topics sharing the same key).

---
A number of enhancements have been made to the triggering of subtopics from a master topic. The new ActorTopicEntry property **autoSuppress** now controls the listing of suggested topics when a master TopicEntry triggers a list of subtopics through its keyTopics property; for example where an AskTopic that responds to ASK FRED ABOUT ISLAND has keyTopics of 'island' that in turn causes the game to suggest a number of subtopics (e.g. "What is this island called?", "Where is this island?", "How many people live here?") that the player can then choose between. Setting autoSuppress to true (the default) on the master topic (e.g., AskTopic @tIsland) will suppress the suggestion of the master topic while any of its subtopics (e.g. "Where is this island?") is in the current list of suggestions.

---
The ActorTopicEntry class also has a new **autoSuppressSubTopics** property, which is the complement of the above autoSuppress property. If autoSuppressSubTopics is true (the default) then if a player changes the subject from one master topic to another (e.g. from ASK ABOUT ISLAND to ASK ABOUT WEATHER) then the subtopics suggested by the first master topic (e.g., "Where is this island?") will have their curiositySatisfied property reset to nil, so that they will no longer appear in response to a TOPICS command (unless and until the player types ASK ABOUT ISLAND) again. This is intended to model the player/player character's shift of attention and to declutter the list of suggested topics.

---
The ActorTopicEntry class also has a new **arouseKeyTopics **property. If this is true (the default) there is no need to include <.arouse key> before 'key' in the keyTopics property of an ActorTopicEntry that's designed to suggest a list of subtopics (although doing so will still also work). This means that instead of writing `keyTopics = [<.arouse key>, 'key']` you can just write `keyTopics = ['key'] `(if you want all the topics keyed by key to have curiosityAroused set to true). The new activateKeyTopics (by default nil) works similarly to activate the same subtopics.

---
The ActorTopicEntry class also has a new **lastConvResponse** property. This is mainly intended for ActorTopicEntries that are mixed in with StopEventList, where the final response in the list is not something said by the actor but the narrator's summary of what the actor said previously. Setting lastConvResponse to -1 (typically) will abbreviate a useful coding pattern that was previously needed to treat the final response as a non-conversational one that did not need to be suggested.

---
The TopicGroup class now has a contents property and a **curiosityAroused** property. The contents property contain a list of all the topic entries located in this TopicGroup. If the curiosityAroused property is not set to -1 (the default) it will be copied to the curiosityAroused property of all the contained topic entries at game startup/preinit. This can be useful in setting up groups of subtopics to be suggested by a master topic.

---
A new **Scenery** class has been added to facilitate the creation of multiple Decorations. Instead of having to create a number of Decoration objects individually, the Scenery class allows you to define a related set of decorations on a single object with minimal typing, for instance the following would be equivalent to five different Decoration objects placed in the forest location:

  ``` Scenery @forest
   [
      ['trees; oak ash beach pine;;them' 'A mix of trees, oak, ask, beech and pine, surround you on every side. '],`
      ['branches;;;them', 'All around you the branches are laden with twigs and leaves. '],`
      ['leaves';green;; them', The leaves are all varies shades of green. '],`
      ['twigs;;;them', nullObj]`
      ['sunlight; dappled', 'Dappled sunlight filters through the leaves and branches overhead. ']  `
   ] 
```

The nullObj in the 'twigs' line causes any attempt to refer to the twigs to be responded to with "That's not something you need to refer to. "

---
The **Consultable** class now has a topicEntryList property which can be used to automate the creation of simple ConsultTopics in a manner analogous to the creation of Decoration objects by the new Scenery class introduced above.

---
There is now a **SpecialVerb** class that can facilitate handling commands that apply to only a handful of objects in a game. For example, if a game has a doorbell that can be rung by being pushed, instead of having to define a new Ring Action and VerbRule(Ring) and dobjFor(Ring) blocks on both Thing and the doorbell object just to handle this one case, you can simply define:

`SpecialVerb 'ring' 'push' @doorbell;`

---
The say() function has been tweaked so that it can now display the names of enums; for example say(small) now outputs 'small'. Internally the enum names are stored in the LookupTable enumTabObj.enumTab in english.t. Some of the string name equivalents of enums are predefined in this table; any that are not at added at preinit. This is to allow translators to provide own-language equivalents of enum names, so that, for example, say(small) might output 'petit' in a French game.

---
There has been some reworking of the knowledge framework, principally to facilitate distinguishing player knowledge from player character knowledge where these might diverge (especially when the player character can change in the course of play). As before, anything that have been revealed (typically through gReveal(tag) or <.reveal tag>) is stored in the table of revealed tags on libGlobal, but is now also stored in the informedAboutTab on the current player character. If the player character changes, therefore, the new player character will no longer inherit the old player character's knowledge (as stored in its informedAboutTab) but may start out with a different set of knowledge of its own (encapsulated in its own informedAboutTab).

Additionally, the Thing methods setKnowsAbout(obj) and knowsAbout(obj) can now take a inform/reveal string tag as its argument as well an an object. so that setKnowsAbout(tag) has the same effect as setInformed(tag) and knowsAbout(tag) the same effect as informedAbout(tag) when tag is a single-quoted string. The new macro gKnown(tag), which expands to (gPlayerChar.knowsAbout(obj)) can thus be used to test for the player character's knowledge both of objects and of facts encapsulated in string tags (which could conceivably differ from what has been revealed.

The new Thing property initiallyKnowsAbout can used to store a list of objects and tags the Thing in question (usually but not necessarily an actor) starts the game already knowing about.

---
The methods and properties relating to the informed mechanism have been moved from Actor to Thing. This is in part to ensure that they work on the player character object if it has been defined as a Thing, but also to allow it to be used with inanimate objects (such as Consultables) which may also 'know' (be informed about) certain facts, things and topics.

---
Thing now has a new forget(tag) method that causes the Thing (usually an Actor or Consultable) forget all about having been informed about tag.

---
The behaviour of the CONSULT ABOUT and THINK ABOUT actions have been tweaked to avoid a problem that could arise if they used the <.reveal> tag (or used the reveal mechanism some other way): previously the library called the setInformed method of any actor within hearing distance whenever something was revealed on the basis that they'd overhear the conversational exchange in which it was revealed, but, of course, NPCs shouldn't overhear the player thinking or looking things up. This would only be a problem if the player character thought about or looked things up in the course of a conversation, but since these things could happen these actions now suspend the conversational context (by setting the current interlocutor to nil) while the THINK ABOUT and CONSULT ABOUT actions are handled, and then restore the current interloctor (if there was one). This should ensure that bystanders no longer overhear thoughts or whatever the player character looks up in the course of a conversation.

---
The <.known val> tag can now be used with fact tag names as well as object names provided that val is not a valid object name if it's intended to be a fact tag name. To force a fact tag name that would otherwise be a valid object name to be invalid, you can preface it with a special character (by default, '$') which will then be stripped from the start of val before it's used.

These changes should all be backward compatible with existing game code apart from marginal differences in what gRevealed() and <.reveal> do. The differences may be more apparent on games in which the player character changes in the course of play and which already test for the new player character's knowledge via its informedAboutTab, but the practical impact on most games is likely to be minimal.

---
As a further refinement to the knowledge model, the Thing function setInformed(tag, arg?) and the libGlobal function setRevealed(tag, arg?) now have an optional second parameter arg. If this is supplied it will stored as the value of the tag key in the associated LookupTable. Both functions can also be used to change the value of an existing entry.

---
The library also now defines a set of enums, likely, dubious, unlikely, and untrue, for possible additional values of this second parameter, allowing games to track the level of credence an actor gives a piece of information (with the default value true retained for items accepted as true). As yet the library does nothing with these values (apart from one case in the new Fact Relations extension), so it will be up to game authors to use --- or not use --- them as they see fit.

These enums can be used in <.reveal> and <.inform> tags by placing an = sign directly between the tag name and the enum (or other value), e.g. <.reveal troubles=dubious>. For further information, see the new section on Knowledge, Truth and Belief in the library manual.

---
The new (and currently experimental) **Belief Calculations** extension implements various calculations involving the belief enums likely, dubious, unlikely and untrue (together with true) when combined using various operators for AND, OR and NOT (or COMPLEMENT). It does not require the new Facts module, but neither does it provide a particularly realistic simulation of how most people reckon these things. For further details, see the comments in beliefcals.t.

---
There is also a new **Facts** module that extends the adv3Lite knowledge system by allowing game authors to define Fact objects that encapsulate (and help to track and use) the information associated with <.reveal> and <.inform> tags, so for example there can be Fact object called 'rain-tomorrow' that encapsulates what information has been revealed by a <.reveal rain-tomorrow> tag and who knows about it and what game objects or topics it concerns. In this context a Fact is something that has been asserted to be true by some person or object (e.g. book) in the game; not something that is necessarily in fact true.

---
The functionality of the optional Facts module can be further extended by the new **Fact Relations** extension. This extends the functionality of the Facts module by defining a number of relations involving Facts and using them to enhance the conversational abilities of NPC, for example by enabling NPCs to steer conversations towards desired goals through a chain of related topics.

---
The handling of Thoughts has been tweaked to allow for games in which there are multiple player characters who should each have their own set of Thoughts.

---
Room and Region now have a new **isFamiliar(prop)** method that farms out the question of familiarity to the prop property of the Room or Region in question. If the optional prop parameter is not supplied, it defaults to &familiar. The setPlayer() function now loops through all the Regions in the game to set their rooms to the appropriate familiar property for the new player char (if this is different from the old one). This all allows games to track the familiarity of Rooms and Regions to different actors when their knownProp properties differ.

---
In additional to all these enhancements to the cognitive abilities of NPCs, there are some initial steps to modelling their affective states. Each Actor now has a **mood** property and a **stance** property (meaning stance towards the player character, although ambitious game authors can also set and test actor stances towards other actors provided the full adv3Lite library is present). The different possible moods and stances are defined in objects of the Mood and Stance classes. The library definea a number of these but it is very straightforward for game code to define more if desired.

---
The functionality of the **DSDoor** class has been slightly enhanced (to bring it closer to that of SymDoor) and the standard library now also has DSPassage, DSPathPassage, DSStairway and DSTravelConnector classes to allow passages and stairways to be defined as single objects instead of pairs of objects. In addition to bringing the convenience of these classes to the standard library, this more clearly separates the provision of double-sided (aka two-way) travel connector objects from the original function of the SymConn extenstion, which is to automate the setting up of reciprocal map connections.

---
In turn the SymConn extension has been radically refactored to leverage the new DSCOn classes in the main library. It should still, however, work in exactly the same way as before from the perspective of game authors, except that as the underlying class inheritance hierarchy has changed, modifying classes higher up in that hierarchy may conceivably have different effects from before (e.g., SymDoor now inherits from Door, via DSDoor, so a modification to Door would now affect SymDoor, which it would not have done previously).

---
There is now a **maxItemsCarried **capacity that defines the maximum number of items an actor can carry regardless of their bulk (or weight). This is checked in addition to the bulk the actor is carrying. This allows game authors to limit the number of items an actor (especially the player character) can carry in addition to the maximum bulk they can carry. The default value of maxItemsCarried is very large (100,000) so this unlikely to be a limit ever reached unless the game author overrides it to a lower value. If the player character is holding an appropriate BagOfHolding, the game will attempt to move carried items to it if either the bulkCapacity or the maxItemsCarried is exceeded.

---
The library now defines a new **sLoc(where)** macro that can be used to abbreviate defining the subLocationof items initially located in an object's remapXX SubComponents. This means that instead of having to type `subLocation = &remapIn` one can just write `sLoc(In)` (and similarly for On, Under and Behind).

---
The Thing class now defines a new **preAction(lst)** method, which is called on the actor (usually the player character) just before the relevant Doer is invoked. By default it doesn't do anything, but game code can use it to intervene in an action before it gets going. This is provided principally to cater for the situation in which the player character is incapacitated, through being tied up or paralysed, for example, and the game author wants to rule out all but a handful of actions before any standard verify messages are displayed. This could be done with Doers, but would require the definition of three (or possibly four) Doers to catch every type of action, whereas preAction(lst) allows you to catch them all in one place, allowing a small number (such as SystemActions, Look and Think) to proceed, while stopping all the rest with exit or abort. The lst parameter contains details of the action that's about to be attempted: `lst[1]` is the action itself, while the other elements are the direct, indirect and auxiliary objects (if any) of the proposed action.

---
The two new libGlobal properties lastTopicMentioned and lastFactMentioned attempt to keep track of the most recent topic and fact mentioned in the current conversation (which will be nil if no conversation is currently in progress). These properties can be also be referenced by the macros gLastTopic and gLastFact. For this purpose, a 'fact' is represented by the string tag last output by a <.reveal tag> or <.inform tag>.

---
There is a third new libGlobal property, agendaItem, intended for internal use by the library only. It is set by the AgendaItem class and its subclasses just before calling invokeItem() and reset to nil just after, and so can be referenced by any objects (particularly InitiateTopics) that might be invoked from the AgendaItem's invokeItem() method so they can access the AgendaItem that invoked them. This in turn has enabled three new properties on the InitiateTopic class, namely agendaItem (the AgendaItem that triggered the InitiateTopic), reasonInvoked (the reason the AgendaItem was invoked, relevant only if is a ConvAgendaItem, as is likely to be the case if it's invoked an InitiateTopic) and defaultInvocation which is true only if the ConvAgendaItem that invoked this InitiateTopic was in turn triggered by a **DefaultAgendaTopic**.

---
The **AgendaItem** class now has new endCondition and executeOnce properties that can (optionally) be used to control when its isDone property becomes true. If executeOnce is true, then isDone will be set to true after the first invocation of invokeItem(), while endCondition can be defined as a method or expression that is checked both immediately before and immediately after invokeItem() is called and sets isDone to true if endCondition evaluates to true.

---
There is also a new **gActorRoom** macro that expands to (gActor.getOutermostRoom).

---
The library now defines a pair of new templates for the **CommandTopic** class to facilitate defining their matchDobj and matchIobj properties.

---
Some work has been done on documentation. This manual now has a new Task Topical Guide to make it easier to find the information you're looking for. The Adv3Lite Tutorial has been updated to showcase the DSDoor class (as well as the Door class). There has been a similar light revision of Learning TADS 3 with AdvLite.

---
The library's typographicalOutputFilter inserts an n-space between the closing punctuation of one sentence and the start of the next. The new property typographicalOutputFilter property sentenceSpacer allows this to be changed to something else, such as a single normal space.

---
The valToSym(val) function defined in debug.t (and hence only available when a game is compiled for debugging) has been tweaked to work a little better when val is an anonymous object. Intead of returning (the somewhat unhelpful) '???' as it did before, it now returns val.name, provided val provides a name property. This in turn enables more helpful output from some debugging commands.

---
There have been some tweaks to the **DerivedRelation **class in the Relations extension designed to make it easier to use and debug.

---
Some of the longer methods on TravelAction have been broken down into smaller ones to make it easier for user code to customize the handling of travel (I recall seeing this being desired a while back on intfiction.org). This should not result in any changes to the way the library handles travel.

---
There has been a minor reorganization of library variants. What used to be called adv3Liter is now called adv3Litest, while the name adv3Liter is now applied to a library variant included all the core modules plus many (but not all) of the optional ones, to give a usable, but truly 'liter' version of the library comparable in power to Inform 6 or TADS 2 with a few extra features. For a fuller explanation see the new section on Options and Alternative Libraries — Lite, Liter and Litest.

---
Fixed bug in ResolvedTopic.getBestMatch (gTopicMatch) that could make it prefer a dummy Topic created by the parser to a Topic object defined by the game author, leading to topics mysteriously failing to be matched as expected.

---
Fixed bug which could cause an ActorTopicEntry to be counted as not having been conversational after its topic response had been displayed (which could cause errors in the library's internal bookkeeping). The handling of ActorTopicEntries now tracks a new wasConversational property.This mostly affected TopicEntries mixed in with an EventList class where advancing the curScriptState could affect whether or not the TopicEntry was to be regarded as conversational, e.g. because the final entry in a StopEventList might be treated as a summary of what was said in previous entries rather than a conversational response.

---
Fixed some bugs in the Relations extension in the handling of inverse relations.

---
Fixed bug with the QueryVague action that caused a run-time error if the player enterered an 'incomplete' query command like ASK WHY or ASK WHO. If there is an available QueryTopic with the right qType, the command will now match it, otherwise it will be treated as not matching anything other than the appropriate kind of DefaultTopic.

---


# Version 1.6.2 01-March-2024

The behaviour of the DROP action has been changed to allow objects to be dropped directly from a BagOfHolding (or other containers, if game authors so wish). The new Thing property canDropContents controls whether or not a DROP command will attempt an implicit TAKE FROM on an object an actor wishes to drop, when the object is in a container (on which canDropContents is defined) held by the actor. By default, canDropContents is true on the BagOfHolding class and nil on everything else (the logic of this being that players might reasonably expect a BagOfHolding to act as a direct extension to their inventory without requiring any further inventory management busy work). Game code can, of course, define canDropContents as true on other container objects if it is desired to extend this behaviour to them as well.

To facilitate this new behaviour, the handling of the DROP action now employs a new **objCarried** PreCondition.

---
The definition of gVerifyIobj has been changed so that it evaluates to a new dummy failVerifyObj if gTentativeIobj[] is an empty list, thereby preventing potential runtime errors if an attempt is made to evaluate gTentativeIobj in this situation. A similar change has been made to gVerifyDobj. The new failVerifyObj is defined to fail all actions at the verify stage as being inaccessible, so should never be used as a valid object choice for any command.

---
The Thing class now defines allowImplicitSay = nil in order to avoid warnings that might otherwise arise when compiling without the file actor.t present (which might occur, for example, when using adv3Liter).

---
The Room class now defined smellSize = large and soundSize = large, which gives better results if the player enters a command to smell or listen to the current location (e.g. SMELL DINING ROOM).

---
The order of events in Actor.travelVia() has been tweaked so the departure message is displayed just before the travel takes place instead of just after. This ensures that the direction-specifc departure message is shown instead of the generic one, as previously.

---
There is now a new **DSDoor** (double-sided door) class which allows a straightforward door to be implemented as a single object instead of having to define each side of the door as a separate Door object. While this to some extent duplicates the function of the the SymDoor class defined in the symconn extension, the DSDoor class allows simpler doors to be implemented without needing to include the symconn extension, the full functionality of which game authors may not always want.

---
A runtime error could occur if a command such as PUT PEN was issued near the start of the game, before any previous commands had selected an indirect object. The change to the definition of gVerifyIobj is one of a series of tweaks designed to fix this bug, the other main one being a small tweak to Parser.selectObjs() to prevent it trying to disambiguate unnecessarily.

---
Several problems with Attachables (and related classes) have been sorted out, and the Attachable family of classes streamlined. The code for attaching and detaching is now defined on SimpleAttachable in such a way that it can be inherited by the other Attachable classes. The attachedTo property should now be regarded as read-only. With one exceeption, there should be no change to the way these classes behave, except that they should now behave more reliably.

POSSIBLE RISK OF INCOMPATIBILITY. The one exception is that if a SimpleAttachable starts out attached to another object, then the object to which it starts out attached should be defined on its initiallyAttachedTo property instead of the attachedTo property as previously. (This is to facilitate greater consistency in the implementation elsewhere).

---
The disambiguation prompt now enumerates the options the player can choose from, e.g. "Which coin do you mean? **(1)** The gold coin on the table, **(2)** The gold coin on the floor, or **(3)** The silver coin?", to allow players to select one of the options by simply typing the appropriate number. Currently, this works with a list of up to 12 options, on the assumption that a player should never normally be presented with a disambiguation list even that long.

If this new behaviour is not desired it can be disabled by setting libGlobal.enumerateDisambigOptions to nil. It can also be toggled on and off under player control using the command TOGGLE DISAMBIGUATION ENUMERATION which can be abbreviated to TOGGLE DISAMBIG ENUM or just DISAMBIG ENUM.

---
Added a chapter on Library Macros the manual.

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
Fixed several other meessages for TIActions that could cause run-time errors if they referenced the iobj before it had been fully resolved.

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
Changed the English language grammar for the implicit TELL ABOUT command to avoid the parser misinterpreting commands of the form TELL HER ABOUT FOO (for which the parser was misinterpreting HER as a possessive and replying with contextually inappropriate statements such as "Martha doesn't appear to have any about foo.")Version 2.1 (03-Jul-2024)
The behaviour of the MoveTo action has be modified (with a small RISK OF AFFECTING EXISTING CODE). The previous behaviour could often prove counter-intuitive or confusing. The main purpose of the MOVE TO command was and is to allow notional relocation of objects to a particular vicinity within a room, e.g. so that the player might need to use the command MOVE CHAIR TO BOOKCASE before standing on the chair to reach the top shelf of the bookcase, in which case the chair's movedTo property becomes set to the bookcase (for game code to check). But this probably doesn't feel like the expected behaviour when the indirect object of a MOVE TO command is a container or surface. e.g. MOVE PEN TO BOX or MOVE BOOK TO SHELF, so now when the indirect object of a MOVE TO command is a container, the command will be converted to PUT IN and when it's a surface the command will be converted to PUT ON.

There were in any case a number of issues with the original use of MOVE TO. For one thing, if the direct object of a MOVE TO command was on, in, under or behind something it remained on, in, under or behind that thing even after it had been moved, which seems illogical, so MOVE TO now performs an implicit TAKE under such circumstances and then deposits the direct object in the location of the indirect object (e.g. MOVE BOOK TO DOOR when the book is on a shelf would result in the book being taken for the shelf and left in the outermost room, notionallly next to the door). Conversely, as things stood, the book's movedTo property would remain unchanged thereafter even if the book was picked up and carried around, which was clearly a bug; so now calling the moveInto() method on any object resets its movedTo property to nil.

Finally, although the MOVE TO action reports (and reported) that A had been moved to B, there was no indication of that in subsequent room listings, so now the the listing of a miscellaneous object will be followed by ' (by the whatever)' when the object's movedTo property is whatever. To suppress this behaviour you can set the showMoveToInfo property on the appropriate lister (e.g. lookLister) to nil.

There is now a new MoveAwayFrom action (e.g. MOVE CHAIR AWAY FROM BOOKCASE) that undoes the effect of a MoveTo action by resetting the movedTo property of the direct object to nil. In the event that the direct object has not been moved to the indirect object but is in, on, under, or behind the indirect object the MOVE FROM action is converted to a TAKE FROM action.

There have also been some minor modifications to the Immovable class. Although this class is strictly defined as referring to objects that cannot be taken, it may seem counterintuitive that they previously could be moved (e.g. MOVE HEAVY TABLE TO DOOR). On the other hand, there some objects, such as heavy trolleys, that clearly can be pushed from place to place although they can't be picked up and carried around. The isMoveable property of the Immovable class has therefore been redefined to be true if and only if the Immovable object can PushTravel (or PullTravel). Also, the cannotMoveMsg (on Thing, and hence on Immovable than inherits from Thing) has been changed to 'The whatever won't budge' instead of simply taking its value from cannotTakeMsg.

There have also been some minor modifications to the Immovable class. Although this class is strictly defined as referring to objects that cannot be taken, it may seem counterintuitive that they previously could be moved (e.g. MOVE HEAVY TABLE TO DOOR). On the other hand, there some objects, such as heavy trolleys, that clearly can be pushed from place to place although they can't be picked up and carried around. The isMoveable property of the Immovable class has therefore been redefined to be true if and only if the Immovable object can PushTravel (or PullTravel). Also, the cannotMoveMsg (on Thing, and hence on Immovable than inherits from Thing) has been changed to 'The whatever won't budge' instead of simply taking its value from cannotTakeMsg.

The Scene class now has turnsActive property (to indicate how many turns an active Scene has been happening).

The Thing class now has [altVocab](https://github.com/EricEve/adv3lite/wiki/Change-Log/thing.htm#altvocab) and useAltVocabWhen properties that can be used to change the Thing's vocab (and hence also its name) at run-time according to a user-defined condition (when what you want to do can't be handled by a [State ](https://github.com/EricEve/adv3lite/wiki/Change-Log/thing.htm#manipulatevocab)object, which is otherwise still the preferred method).

Facilities for [hyperlinking and enumerating](https://github.com/EricEve/adv3lite/wiki/Change-Log/suggest.htm#hyper) lists of suggested conversational topics have now been expanded. It was possible to hyperlink lists of suggested conversational topics in previous versions of adv3Lite, but no commands were available to allow players to access this option. A new HYPERLINK TOPIC SUGGESTIONS command, which can be abbreviated to HYPER SUGGS, has now been added. There is also now an option to enumerate lists of topic suggestions, allowing the player to select one simply by entering the corresponding number at the command prompt. This can be toggled on and off using the new ENUMERATE TOPIC SUGGESTIONS command, which can be abbreviated to ENUM SUGGS. By default both commands are explained to players the first time a list of topic suggestions is displayed.

The way the game chooses which [SpecialVerb](https://github.com/EricEve/adv3lite/wiki/Change-Log/specialaction.htm) to use (in the event that there's more than one that matches the verb phrase entered by the player) has been enhanced to take into account how well the noun phrase entered by the player matches appropriate objects in scope. In addition, SpecialVerb now defines tentativeDobj and tentativeDobjList properties which can be tested in its when condition.

The SpecialVerb class now has a new exclusions property that extends the range of non-standard verbs a SpecialVerb can safely match to those that partially match verbs defined in the library (or elsewhere in game code). For example if you had previously tried to define a SpecialVerb to match PICK X when X is a flower, this would have blocked the standard PICK UP X command (meaning TAKE X). Now you can, for example, define exclusions = ['pick up'] on such a SpecialVerb to stop it matching any command beginning with PICK UP, thereby allowing the normal meaning of PICK UP to continue to be recognised correctly.

The Actor/AgendaManager methods setStat(val), addToAgenda(val) and addToPendingAgenda(val) now test that val is a valid parameter (i.e. that it refers to an ActorState or AgendaItem belonging to the Actor) and will issue a warning rather than going ahead to change ActorState or add an AgendaItem if val is not a valid value.

There is now a new Redirector method askMissingLiteral(action, role), which is therefore available on Things, Doers, Actions and ActorTopicEntries but is most likely to be useful in the action section of a dobjFor(Whatever) block on a Thing or in the execAction() method of an IAction, where it can be used to ask for the missing literal argument to a vaguely phrased command like TURN DIAL or WRITE. The various LiteralActions and LiteralTActions defined in the library have been adapted to make use of this where appropriate, so that players will be prompted to supply the missing literal, thereby allowing the fully-specified action to go ahead.

There is now a new reportPostImplicit() macro for use in the action section of xObjFor() blocks, to allow one or more custom reports to be immediately appended to the implicit action reports. This is intended for situations where game authors wish to display a customized report for an action which might be performed implicitly, but where displaying the report directly via a double-quoted string (e.g. "You pick the delicate vase up very carefully") clashes with the implicit action reports. In this situation you could instead use the following coding pattern:

   dobjFor(Take)
   {      
      action()	  
      {
         local msg = 'You pick the delicate vase up very carefully. ';
         if(gAction.isImplicit)
            reportPostImplicit(msg);
         else
            say(msg);
			
         inherited();
      }
   }   
The new actionReport() function further allows you to abbreviate this to the following coding pattern:

   dobjFor(Take)
   {      
      action()	  
      {
         actionReport('You pick the delicate vase up very carefully. ');         
			
         inherited();
      }
   }   
The exitLister option now has a new pair of flag properties, showDQSExits and showSQSExits which control whether or not exits which are defined respectively as double-quoted strings or single-quoted strings on the direction property of a room are listed by the exit lister. Hitherto they have not been, but now the default value for showDQSExits is true, which is a potential SLIGHT INCOMPATIBILITY with previous versions of the library. The reason for making this change is that attempting to move in a direction defined by a double-quoted string triggers beforeTravel notifications, so it is logical to suppose that we are modelling travel that has been attempted and then aborted (like an adv3 FakeConnector), so that there would be an apparent exit in that direction. This also more clearly distinguishes the function of defining a single-quoted string on an a direction property (to state why direction that way is either impossible or not worth attempting) from that of defining a double-quoted string there (to suggest that travel is attempted but then abandoned). The previous behaviour can be restored by overriding exitList.showDQSExits to nil.

Some additional [flexibility](https://github.com/EricEve/adv3lite/wiki/Change-Log/fact.htm#flexibility) has been added to the way TopicEntries work with Facts. An optional msg parameter has been added to various TopicEntry and ActorTopicEntry methods to make it easier to customize how a Fact is articulated in the course of a conversational exchange, and a constructor has been defined on the Fact class to facilitate the addition of a couple of TopicEntry methods that allow new Facts to be created on the fly in the definition of a TopicEntry's topicResponse, rather than having to define the Fact separately.

There have been some minor enhancements to the Fact debugging commands. The LIST FACTS command now hyperlinks the names of Facts so that clinking on the name of a listed fact executes the FACT INFO command for that Fact, while the FACT INFO command now shows a bit more information about a Fact in a slightly clearer format.

There have been some minor tweaks to the way Facts are listed by the FactHelper class, particularly in relation to FactThought. The introductory message "You recall" has been replaced by the more neutral "It comes to mind", and where a Fact is not regarded by the player character as true, a parenthetic notice to that effect is appended to the description of the Fact.

There are now a couple of ways to adjust the display of Facts to changes in the circumstances of your game. The new relevant property (on the Fact class), which is true by default, can be set to nil on a Fact that's been rendered irrelevant by developments in a game (e.g. because it refers to a wish that's now been fulfilled); setting it to nil means that it will no longer be listed by the FactHelper class. The new redescFact(tag, newdesc) function allows you to change the desc of the Fact with name tag tag to newdesc, which again may be useful if a change in circumstances changes the way the Fact might be viewed.

The Fact Relations extensions no longer attempts to assign a belief value to incoming information based on its contradicting what the receiving actor already knows or believes, since this can produce unsatisfactory results (there's more than one way to resolve a contradiction and it's probably best left to game code to deal with this if it needs to).

Calling actorSay(msg) on an AgendaItem now calls actorSay(msg) on its associated Actor. This should make it a little more straightforward to use actorSay() in the invokeItem() method of an AgendaItem.

There is now a new str() function that does exactly the same as the intrinsic toString() function except that it also works for enums. This was introduced to allow the library to build a message string involving belief enums (rather than directly outputting an enum through say()) but might well have other uses in game code.
There is now a new pcListedInLook property on the Thing class, which controls whether or not the player character is listed as being in/on the Thing in a room description, e.g., "You are on the old chair. " By default this takes its value from contentsListedInLook. Previously there was no obvious way of suppressing messages of this sort.

The various messages for seeing nothing of interest in/under/behind/through something have been made more consistent with one another.

Fixed bug that prevented an actor from being kissed (and displayed a buggy message in the course of so doing).

Fixed bug in the Fact Relations extension that could cause a nil-object reference run-time error in the nextStep() method of an ActorTopicEntry.

Fixed bug where the parser might look for the owner of a Topic in response to a conversational command and then complain if it didn't find one, so that, for example, ASK BOB ABOUT HIS COUSIN might be met with "Bob doesn't appear to have any cousin" even though there was a 'his cousin' Topic for the parser to match.

Fixed bug that could cause runtime error in Fact.getTargets() if it was called before any targets had been recorded on a Fact.

Fixed bug that partly allowed the player character to talk to actors in another location within a SenseRegion when this was not intended. The fix involves the implementation and use of a new canTalkToObj PreCondition.

Fixed bugs in VerbRule(Query) which could lead to runtime errors.

Fixed bug (or maybe overzealous 'feature') that could sometimes prevent an abbreviated Query or Say command matching what the player most probebly meant when, in another context, their input might have matched a topic with a briefer name; e.g. if the player entered ASK WHEN WEDDING as an abbreviated form of ASK WHEN THE WEDDING WILL BE, this previously might not have been correctly understood if there was a separate 'wedding' topic that matched ASK ABOUT WEDDING.

Fixed bug whereby calling libGlobal.setRevealed(tag, nil) (often implicitly when the second parameter was omitted) reversed the value of gRevealed(tag) instead of leaving it unchanged when it was previously non-nil.

Fixed bug (albeit one that may rarely if ever have manifested itself in practice) whereby the replaceVocab() method failed to reset to their defaults the various properties (such as isHim, proper and plural) that are set by initVocab(). This would only have manifested as an issue in relatively rare cases such as where changing the vocab of an object changed its gender or number or from a proper-named object to a common-named one.

Fixed bug in SpecialVerb whereby SpecialVerbs may not have matched commands entered in upper case.

Fixed a couple of bugs to do with the matching of regular expressions in TopicEntry and SpecialTopic (with thanks to Jim Nelson for catching the errors and suggesting the fixes).