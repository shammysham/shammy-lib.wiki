# What is this?
`ResponseHandler` is designed to allow for more streamlined creation of responses via interfaces. The practice of creating interfaces to add additional responses is pretty well-established in STS modding, so this does not attempt to rock the boat, instead formalizing what are considered to be standard practices. It does _not_ do the work of patching basegame for you. All it does is provide any easy-to-use framework for creating these responses that can be easily expanded and reused by other modders.

# Responsive Interfaces
The following interfaces can be used to set the trigger locations for a given class. When creating a new `Responsive` interface, you should extend _only_ the items from this list which you need.
* `RelicPermissible` - if this interface is attached to an AbstractRelic, it will trigger
* `PowerPermissible` - if this interface is attached to an AbstractPower, it will trigger
* `TriggersFromHand` - if this interface is attached to an AbstractCard, and the instance of the card is in the player's hand, it will trigger
* `TriggersFromDrawPile` - if this interface is attached to an AbstractCard, and the instance of the card is in the player's draw pile, it will trigger
* `TriggersFromDiscardPile` - if this interface is attached to an AbstractCard, and the instance of the card is in the player's discard pile, it will trigger
* `TriggersFromExhaustPile` - if this interface is attached to an AbstractCard, and the instance of the card is in the player's exhaust pile, it will trigger

It may be tempting to assign all possible interfaces for compatibility, but this is an unnecessary performance hit; if another mod wishes to use a `Responsive` interface on a type which is not supported by what it extends, it can do so be registering the interface to the new type (see Adding Behavior to an Existing Interface, below)

NOTE: If you assign multiple `TriggersFrom*` interfaces, you will need to override the `triggersFrom` method, since each one implements a default. I would recommend simply taking the `or` of the interfaces you are using. For example, if you implement both `TriggersFromDrawPile` and `TriggersFromDiscardPile`, you might override the method like this:
```java
@Override
default boolean triggersFrom(TriggerLocation location) {
  return TriggersFromDrawPile.super.triggersFrom(location) || TriggersFromDiscardPile.super.triggersFrom(location);
}
```

# Creating a Responsive Interface
`Responsive` interfaces are intended to be implemented as a `@FunctionalInterface`, with a single abstract method (SAM) that must be implemented by classes the interface is attached to. See the example below:
```java
@FunctionalInterface
public interface ScryResponsive extends RelicPermissible {
  void onScry();

  static void fire() {
    ResponseHandler.all(ScryResponsive.class).forEach(ScryResponsive::onScry);
  }
}

```
Then, in the location that you wish to have trigger a response (either in a class you control, or in a patch), you would simply call the `fire` method. See below an example patch to `ScryAction.class` that calls this method (for specifics on patching, please see https://github.com/kiooeht/ModTheSpire/wiki/SpirePatch):
```java
@SpirePatch(
    clz = ScryAction.class,
    method = "update"
)
public static class ScryActionPatch {
  @SpireInsertPatch (
     locator = Locator.class
  )
  public static void triggerScryResponsiveRelicsOnScry(ScryAction __instance) {
    ScryResponsive.fire(); // <-- see the way this is invoked here, as a one-liner. All ordering is handled by ResponseHandler
  }
}

// snipped Locator.class
```

All `Responsive` interfaces should implement a static `fire` method, as shown above. `ResponseHandler.all(Class<? extends Responsive> function)` will return all objects that may potentially have responses to this interface in the following order:
* Player powers
* Relics
* Cards in hand
* Cards in draw pile
* Cards in discard pile
* Cards in exhaust pile
* Monster powers

Using `ResponseHandler.all` is _important_! This is what allows `ResponseHandler` to check additional types besides what was specified on the interface. Note that this is not a performance concern; `ResponseHandler` will only return objects that are either
1. The appropriate type for one of the interfaces that was implemented (ie: an `AbstractRelic` with an interface that extends `RelicPermissible`), or
1. One of the additional types that was registered to the interface (see Adding Behavior to an Existing Interface, below).

If you wish to have all implementers of the `Responsive` interface you create perform the same action, you can do so by defining a `default` method instead of a SAM that gets invoked. However, note that if you do so, you must not assume anything about the types to which interface is attached, since any of the above listed items may be used. This should really only be done if you are creating an interface for logging purposes.

# Adding Behavior to an Existing Interface
Suppose that you see an interface that has been properly set up by another modder, but does _not_ support a type that you would like to respond to. For example, they implemented `RelicPermissible`, but you'd like to also respond with an `AbstractPower`. `ResponseHandler` offers a simple way to do this. Simply call the appropriate method below in your main mod file to register a class with `ResponseHandler` as able to respond to a new type:
* `registerRelicListener(Class<? extends Responsive> function)` - allow relics with the given interface to automatically fire the response
* `registerPowerListener(Class<? extends Responsive> function)` - allow powers with the given interface to automatically fire the response
* `registerHandTriggerListener(Class<? extends Responsive> function)` - allow cards with the given interface to automatically fire the response when in the player's hand
* `registerDrawPileTriggerListener(Class<? extends Responsive> function)` - allow cards with the given interface to automatically fire the response when in the player's draw pile
* `registerDiscardPileTriggerListener(Class<? extends Responsive> function)` - allow cards with the given interface to automatically fire the response when in the player's discard pile
* `registerExhaustPileTriggerListener(Class<? extends Responsive> function)` - allow cards with the given interface to automatically fire the response when in the player's exhaust pile

NOTE: You do not need to call `register` for interfaces you create - adding the appropriate `Responsive` type takes care of this for you. These methods are only needed to add new behavior to a type you do not control.