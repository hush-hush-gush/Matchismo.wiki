## Required Tasks

### Completed
- Your application this week is still required to play both the Set and Playing Card

matching games (in separate tabs) and must show the score and allow re-deals, but you

can remove the UI for showing the result of the last card choice as well as the History

MVC added last week.

- Cards must have a “standard” look and feel (i.e. for Set, 1, 2 or 3 squiggles, diamonds

or ovals that are solid, striped or unfilled, and are either green, red or purple; for

Playing Cards, pips and faces). You must draw these using UIBezierPath and Core

Graphics functions. You may not use images or attributed strings for Set cards. The

drawings on the card must scale appropriately to the card’s bounds. You can use the

PlayingCardView from the in-class demo to draw your Playing Card game cards.


***
### Not Completed

- When a Set match is successfully chosen, the matching cards should now be removed

from the game (not just blanked out or grayed out, but removed from the UI entirely).

> PlayingCardView and SetCardView UIView classes will go into the foreground and fly off the screen in the top left corner.  To do this I will call a method in the view controller that animates their new origin within 1 second to the top left corner.  Options will include an ease-in-ease-out and no user interaction.  Think about calling a block animation and using weakSelf to call a second method to remove the views from the superview.

> Update the max_card_selection branch by fixing some problems with the Set Card Game that are lingering.  Issues to fix are: 1) Cards are not removed from view or chosenCards when match occurs, 2) more than 3 cards can be selected.

> 1) update the setter for self.match (setMatch:) in MatchingGame. Updated SetCardGame to more reliably update card status in a match and nonmatch situation by adding setMatch: method in MatchingGame. DONE

> 2) problem with cardViews setting their own "selected" variable to animate the selection being detached from SetCardGame's matching and choosing of cards.  MVC viable solution needed.  The problem arises when the cardGame finally has 3 cards selected.  Either a match occurs or a match doesnt, but the code tries to match the cards.  No problems when a match occurs.  When a match does not happen, we are left with three cards that are set as isChosen = NO but the cardView does not know this.  It still thinks the card is chosen.  So far my ideas for updating within the "UpdateUI" method haven't worked because you cannot just update every card to its chosen status because we have multiple cards being chosen before a match.  Maybe there is a flag of sorts in the cardGame code that can represent status between a match.

> UPDATE: upon inspection, the match BOOL does not function optimally because it has two states (YES or NO).  This does not serve our game well because it has 3 states in its current iteration.  These are 1) awaiting user choice, 2) middle of turn, 3) match test with YES or NO result.  One could argue that 1 and 2 are the same, but they aren't because the controller needs to know if the model is mid turn or not to communicate to its views what state to present.  Solve this by adding a game state NSString with a public method accessible by the controller to grab its keys.  Done, next step is to add functionality in SetCardView (or CardView) for selected behavior and de-selecting all at once.

- As in a real game of Set, the user should start with 12 cards and then have the option

of requesting 3 more cards to be dealt at any time if he or she is unable to locate a

Set. Do something sensible when there are no more cards in the deck.

- Use a flip transition to animate choosing cards in the Playing Card game (so that the

cards look like they are being flipped over when chosen).

- The arrival and departure of cards must be animated and, as they come and go, you

must automatically adjust the layout of the cards in your user-interface (i.e. their size

and position) to efficiently use the real estate on screen (i.e. don’t waste space) and

make them all fit.

- Animate re-deals.

- The game must work properly (and look good) in both Landscape and Portrait

orientations on both the iPhone 4 and the iPhone 5. Use Autolayout as much as

possible to make this work. Positioning the cards themselves will require some

additional work (although you are probably already doing this work for some of the

Required Tasks above). None of your code should be specific to any given screen

width or height or orientation (i.e. no “if landscape then” or “if width/height ... then”

code). The bottom line of this task is that your MVCs’ Views should look good in any

reasonably-sized bounds rectangle.

- The movement of the elements inside your UI that occur in response to device

rotation must be animated (Autolayout already animates any changes it makes for you,

but any other layout changes that you do in code must be animated by you).

- Use a UIDynamicAnimator to allow the cards in either game to be gathered up into a

pile via a pinch gesture. Once gathered, the stack of gathered cards must be able to

be moved around (via a pan gesture). Tapping on the stack will return the cards to

their normal positions (animated, of course) unharmed.