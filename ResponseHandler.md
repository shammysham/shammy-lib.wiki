# ResponseHandler

ResponseHandler is designed to allow for more streamlined creation of responses via interfaces. It does _not_ do the work of patching basegame for you. All it does is provide any easy-to-use framework for creating these responses that can be easily expanded and reused by other modders.

## Responsive Interfaces
The following interfaces can be used to set the trigger locations for a given class. When creating a new Responsive interface, you should extend _only_ the items from this list which you need.
* `RelicPermissible` - if this interface is attached to an AbstractRelic, it will trigger
* `PowerPermissible` - if this interface is attached to an AbstractPower, it will trigger
* `TriggersFromHand` - if this interface is attached to an AbstractCard, and the instance of the card is in the player's hand, it will trigger
* `TriggersFromDrawPile` - if this interface is attached to an AbstractCard, and the instance of the card is in the player's draw pile, it will trigger
* `TriggersFromDiscardPile` - if this interface is attached to an AbstractCard, and the instance of the card is in the player's discard pile, it will trigger
* `TriggersFromExhaustPile` - if this interface is attached to an AbstractCard, and the instance of the card is in the player's exhaust pile, it will trigger

NOTE: If you assign multiple `TriggersFrom*` interfaces, you will need to override the `triggersFrom` method, since each one implements a default. I would recommend simply taking the `or` of the interfaces you are using. For example, if you implement both `TriggersFromDrawPile` and `TriggersFromDiscardPile`, you might override the method like this:
```java
  @Override
  default boolean triggersFrom(TriggerLocation location) {
    return TriggersFromDrawPile.super.triggersFrom(location) || TriggersFromDiscardPile.super.triggersFrom(location);
  }
```

## Creating a Responsive Interface

## Adding Behavior to an Existing Interface
Suppose that you see an interface that has been properly set up by another modder, but does _not_ support a type that you would like to respond to. For example, they implemented `RelicPermissible`, but you'd like to also respond with an `AbstractPower`. `ResponseHandler` offers a simple way to do this. Simply call the appropriate method below in your main mod file to register a class with `ResponseHandler` as able to respond to a new type:
* `registerRelicListener(Class<? extends Responsive> function)` - allow relics with the given interface to automatically fire the response
* `registerPowerListener(Class<? extends Responsive> function)` - allow powers with the given interface to automatically fire the response
* `registerHandTriggerListener(Class<? extends Responsive> function)` - allow cards with the given interface to automatically fire the response when in the player's hand
* `registerDrawPileTriggerListener(Class<? extends Responsive> function)` - allow cards with the given interface to automatically fire the response when in the player's draw pile
* `registerDiscardPileTriggerListener(Class<? extends Responsive> function)` - allow cards with the given interface to automatically fire the response when in the player's discard pile
* `registerExhaustPileTriggerListener(Class<? extends Responsive> function)` - allow cards with the given interface to automatically fire the response when in the player's exhaust pile

NOTE: You do not need to call `register` for interfaces you create - adding the appropriate `Responsive` type takes care of this for you. These methods are only needed to add new behavior to a type you do not control.