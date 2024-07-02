#Version 2.Version 2.1 (03-Jul-2024)

The behaviour of the MoveTo action has be modified (with a small RISK OF AFFECTING EXISTING CODE). The previous behaviour could often prove counter-intuitive or confusing. The main purpose of the MOVE TO command was and is to allow notional relocation of objects to a particular vicinity within a room, e.g. so that the player might need to use the command MOVE CHAIR TO BOOKCASE before standing on the chair to reach the top shelf of the bookcase, in which case the chair's movedTo property becomes set to the bookcase (for game code to check). But this probably doesn't feel like the expected behaviour when the indirect object of a MOVE TO command is a container or surface. e.g. MOVE PEN TO BOX or MOVE BOOK TO SHELF, so now when the indirect object of a MOVE TO command is a container, the command will be converted to PUT IN and when it's a surface the command will be converted to PUT ON.

---

There were in any case a number of issues with the original use of MOVE TO. For one thing, if the direct object of a MOVE TO command was on, in, under or behind something it remained on, in, under or behind that thing even after it had been moved, which seems illogical, so MOVE TO now performs an implicit TAKE under such circumstances and then deposits the direct object in the location of the indirect object (e.g. MOVE BOOK TO DOOR when the book is on a shelf would result in the book being taken for the shelf and left in the outermost room, notionallly next to the door). Conversely, as things stood, the book's movedTo property would remain unchanged thereafter even if the book was picked up and carried around, which was clearly a bug; so now calling the moveInto() method on any object resets its movedTo property to nil.

---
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

Fixed a couple of bugs to do with the matching of regular expressions in TopicEntry and SpecialTopic (with thanks to Jim Nelson for catching the errors #and suggesting the fixes).1 (03-Jul-2024)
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