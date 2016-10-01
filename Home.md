
### Things to do for Lab 3!

* You need a new enum for eHandStrength
* You need to add a DeckException when draw from an empty deck
* You need to add a HandException when you try to evaluate a hand with != 5 cards.
* The code that calls EvalHand() will have to change (to account for the joker’s unique properties).
* Create a new method in Hand that will return the winning hand out of an ArrayList of given Hands.  The signature for the new method should probably look like:
 public static Hand PickBestHand(ArrayList<Hand> Hands) throws exHand {}
The method should judge a passed list of Hands, returning the best Hand.  If the top two hands are tied, an exception should be thrown (hence, exHand)

***
### Completed
* All the enums to handle Joker
* New Card attribute… Wild… is a Boolean, set to false by default.  Change to true when the card is set to Wild
* You need a new ‘Is-a’ method in Hand to evaluate 5-of-a-kind
* Create a new one argument constructor for Deck (passing in # of jokers)