## Hints

These hints are not required tasks. They are completely optional. Following them may

make the assignment a little easier (no guarantees though!).

- If you used inheritance to design your Controllers last week, the polymorphism part

of the assignment will be a breeze. If you did not, then this is a skill you must master.

Hopefully your OOP skills are such that you know what polymorphism is, but suffice

it to say, you must have a base Controller class which encapsulates as much as

possible that is conceptually in common between the Set game and the Playing Card

game and this base class must have public API for the subclasses to override to

provide game-specific behavior. Each of the two tabs in your application will have a

Controller which is a (different) subclass of this shared base Controller class. Share

as much code and mechanism as possible through this base class.

- If you designed your Model to be highly specific to last week’s assignment (maybe

you specified specific color or shape names in the Model’s API, for example, instead

of just saying colors 1 2 3 and shapes 1 2 3), you’ll have to go back and fix it.

Hopefully this will give you an appreciation for designing reusable, extensible API. A

lot of good API design is taking time to think “how might someone want to use this

in the future?” It would not have been a stretch to think that someone would want to

use different colors or use shapes other than triangle, circle and square (the latter

especially since you knew those weren’t the normal shapes and that we were just

doing that because that’s all NSAttributedString could do for us). It is

understandable if you hardwired these “appearances” into your Model, by the way,

especially if you have really only been asked to program for “homework” in CS

classes (which usually ask you to do a specific thing and often don’t care if your API is

extensible). You will not be docked for doing that this time either, but hopefully the

experience will stay with you when you go out into the “real world.”

- Obviously you will not being using UIButtons to display your cards this week. So you

can remove your cardButtons outlet collection. Likely you’ll want to replace it with

a mutable array (populated in code rather than ctrl-dragged) of your new card views.

- Since cards will be coming and going in this version, you can’t just drag them out and

place them like last week’s card buttons. You must calculate where to put them as

they come and go. A Grid class has been provided to help you calculate where to put

cards given a certain amount of space, minimum number of cards and specified card

aspect ratio. You can modify it to suit your needs or not use it at all if you wish.

- Also, you’ll very likely want to drag a generic UIView into your storyboard(s) simply to

serve as the boundary area for your cards (unless you plan to have your cards fill up

the entire View of your MVC, but then where will your other UI elements go?). This

UIView does not need to be subclassed because it does nothing except specify an area

on screen and serve as the superview for your card views.

- You will need to enhance your CardMatchingGame, but not that much. Since cards

can now be added to an existing game, your CardMatchingGame will have to hold onto

the deck it was created with, have public API to cause more cards to be put in play

from that deck, and have public API to let anyone who’s interested know how many

cards are currently in play. But that’s it. It’s logic should not have to change.

- Matches now result in the removal of cards. This is much simpler to implement if

you make the architectural decision that this is merely a visual thing rather than part

of the “game play.” In other words, it is strongly recommended that you not have

API in your Model to delete cards. “Remove” them on screen simply by not showing

isMatched cards (but still obey Required Task 6: you cannot just leave “holes” in the

layout of cards).

- Your concrete card game view controller subclasses can be implement with very little

code (less than two dozen lines each is quite possible). If you are finding yourself

writing tons of code in these concrete subclasses, then you may not be designing the

API of your abstract super class effectively enough.

- Note that the third kind of “filling” in a Set card is striping, not shading.

- It is not a Required Task to remove unused code (e.g. attributed string code, history-
displaying code, etc.), but it is generally recommended to do so.

- There are numerous ways to animate the coming and goings of cards. Creativity

will be rewarded! On the other hand, be sure to check the updated Evaluation

criteria this week (i.e. animation quality is part of it).

- The animation of re-deal should make it clear to the user that the current cards are

being discarded and new ones being dealt. For example, just flipping the cards that

are face up back down would be insufficient (that might just look like you are letting

them start the same game again with the same set of cards).

- If you have game-specific animation (i.e. specific to the Playing Card game or to the

Set game), you can still put most of your code in your abstract superclass. For

example, if your subclass will be doing some animation, it can either let the

superclass know how long it is going to take or call the superclass back when the

animation is done or the superclass can simply wait for dynamic animation to settle

back down (if the subclass is only using dynamic animation).

- The “animation in response to device rotation” Required Task might well take

exactly zero extra code. If you’ve implemented the rest of the Required Tasks in a

generic way (i.e. your UI is always appropriate to its bounds and any time your UI

changes anything, it animates that change) this should come for free.

- When you are implementing the pinching of the cards, remember that an

attachment behavior’s length and anchorPoint can be modified at any time and the

animation will instantly adapt.