If you would like to, you can write mods for the Monopoly Deal server. As a warning, the internal code is undocumented in a lot of areas and is subject to heavy changes from version to version. With that said, hopefully this guide can help you in getting started. **It is assumed in this guide that you have experience in Java and with setting up your workspace.**

# Setup

You can reference the mdserver.jar or use a build system, such as Maven or Gradle. If you're using Maven, you need to add Jitpack as a repository and the server as a dependency like so:

[![](https://jitpack.io/v/OldManAlpha/Monopoly-Deal.svg)](https://jitpack.io/#OldManAlpha/Monopoly-Deal)

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

```xml
<dependency>
    <groupId>com.github.OldManAlpha.Monopoly-Deal</groupId>
    <artifactId>mdserver</artifactId>
    <version>v0.7</version>
    <scope>provided</scope>
</dependency>
```

# Creating a Basic Mod

Once you have your workspace set up, you should create a class that extends `ServerMod`.

```java
package com.example.examplemod;

import oldmana.md.server.mod.ServerMod;

public class ExampleMod extends ServerMod
{
	@Override
	public void onEnable()
	{
		System.out.println("I done did make my Monopoly Deal mod!");
	}
}
```

After that, we need to create a file named `mod.json` at the root of the project. This file must define a JSON object with 3 fields: `mainClass`, `name`, `version`. It should look something like this:

```json
{
  "mainClass": "com.example.examplemod.ExampleMod",
  "name": "ExampleMod",
  "version": "1.0"
}
```
To go into detail of what these 3 fields should be:

- `mainClass`: The full name of your main class. This class must extend `ServerMod`.
- `name`: The name of your mod, which cannot contain spaces or periods.
- `version`: The version of your mod.

Optionally, you can specify these fields:

- `dependencies`: An array of names of mods your mod depends on. If any of these mods aren't present, your mod does not load.
- `softDependencies`: An array of names of mods your mod softly depends on. These mods will load before yours, but they don't need to be present for your mod to load.

A `mod.json` with those fields might look like this:

```json
{
  "mainClass": "com.example.examplemod.ExampleMod",
  "name": "ExampleMod",
  "version": "1.0",
  "dependencies": ["ImportantMod"],
  "softDependencies": ["NotVeryImportantMod", "AnotherUnimportantMod"]
}
```

After creating your `mod.json`, you are ready to compile. Insert the jar in your server's `mods` folder and start the server. You will see your mod is loaded and the message is printed in the console.

## Listening to Events

You may listen to a variety of game events, found in [this package](https://github.com/OldManAlpha/Monopoly-Deal/tree/main/server/src/main/java/oldmana/md/server/event). In order to create a listener for events, you must have a class implement [`EventListener`](https://github.com/OldManAlpha/Monopoly-Deal/blob/main/server/src/main/java/oldmana/md/server/event/EventListener.java). Then you can add methods to that class that take the event you want to listen to as the parameter and also tag the method with the `EventHandler` annotation.

```java
public class ExampleMod extends ServerMod implements EventListener
{
	@Override
	public void onEnable()
	{
		getServer().getEventManager().registerEvents(this);
	}
	
	@EventHandler
	public void onTurnEnd(TurnEndEvent event)
	{
		event.getPlayer().chat("I am ending my turn.");
	}
}
```

When a player ends their turn, it will appear in chat that they are saying "I am ending my turn."

## Creating Cards

In the game, each different type of card has a [`CardType`](https://github.com/OldManAlpha/Monopoly-Deal/blob/main/server/src/main/java/oldmana/md/server/card/CardType.java) associated with it that may be used to retrieve general information about the type and construct them. For the vanilla cards, they are all statically accessible in the `CardType` class. As an example, let's make it so when you draw from the deck, you are given a new It's My Birthday card into your hand if your bank is empty.

```java
@EventHandler
public void onDeckDraw(PlayerDrawEvent event)
{
	// If this event is "extra", that means the player is drawing because they have an empty hand
	// We don't want to run this logic if that's the case
	if (event.isExtra())
	{
		return;
	}
	
	Player player = event.getPlayer();
	if (player.getBank().isEmpty()) // Checking if the bank is empty
	{
		// Create a brand new birthday card. All new cards originate in the void
		CardActionItsMyBirthday birthday = CardType.ITS_MY_BIRTHDAY.createCard();
		// Transfer the card from the void to the player's hand
		birthday.transfer(player.getHand());
	}
}
```

As a side note, any new cards that created during the course of a game are automatically put back in the void when the game resets so that the deck isn't contaminated with random cards.


## Creating a Custom Action Card
It is quite easy to create your own action card that performs custom actions. In order to create your own action card, you must create a class that extends `CardAction` and create a `CardType` associated with it. In this example, I'll be creating a card which takes the top card from the discard pile and puts it in the player's hand.

```java
package com.example.examplemod;

import oldmana.md.server.Player;
import oldmana.md.server.card.Card;
import oldmana.md.server.card.CardAction;
import oldmana.md.server.card.CardTemplate;
import oldmana.md.server.card.CardType;
import oldmana.md.server.card.collection.DiscardPile;
import oldmana.md.server.card.play.PlayArguments;

import static oldmana.md.server.card.CardAttributes.*; // Importing the card attribute strings, optional, but looks nice

public class CardActionDumpsterDive extends CardAction
{
	// We must create a CardType associated with this class to provide general information and a factory to create instances
	// This method will be invoked internally. It can have any access modifier, but private is recommended.
	private static CardType<CardActionDumpsterDive> createType()
	{
		CardType<CardActionDumpsterDive> type =
				new CardType<CardActionDumpsterDive>(CardActionDumpsterDive.class, // This class object
						CardActionDumpsterDive::new, // The factory that creates this type of card
						"Dumpster Dive", // The name of the card
						"DDive" // (Optional varargs) Aliases of the card
				);
		// Get the current default template. Before modifying values, this is a straight copy of the parent's template.
		CardTemplate template = type.getDefaultTemplate();
		template.put(VALUE, 4); // Value of card
		template.put(NAME, "Dumpster Dive"); // Name of card
		template.putStrings(DISPLAY_NAME, "DUMPSTER", "DIVE"); // The lines of the card name in-game
		template.put(FONT_SIZE, 6); // The font size of the name in-game
		template.put(DISPLAY_OFFSET_Y, 3); // Vertical offset of the name in-game
		template.putStrings(DESCRIPTION, "Take the top card from the discard pile and put it in your hand."); // The tooltip description of the card. Useful to let a player know what your card does.
		template.put(UNDOABLE, false); // If a card is undoable, the player may undo the card. This generally should not be the case with action cards.
		template.put(CLEARS_UNDOABLE_ACTIONS, true); // If a card clears undoable actions, it prevents any previous cards played during the turn to be undone.
		type.setDefaultTemplate(template); // Apply the default template
		return type;
	}
	
	// This is where we can run the logic for when our card is played.
	// The PlayArguments can be used for more advanced cards, but we will not be using them here.
	@Override
	public void doPlay(Player player, PlayArguments args)
	{
		// Get the discard pile
		DiscardPile discardPile = getServer().getDiscardPile();
		// Get the previously top card in the discard pile. This card is actually the top because it just moved
		// to the discard pile, so we need to get the second to top card.
		int topIndex = discardPile.getCardCount() - 2;
		Card topCard = discardPile.getCardAt(topIndex);
		// Give the player the card
		topCard.transfer(player.getHand());
	}
	
	// Evaluates whether the player can play this card right now, if it is their turn
	@Override
	public boolean canPlay(Player player)
	{
		// Don't allow the player to use this card if the discard pile is empty
		if (getServer().getDiscardPile().isEmpty())
		{
			return false;
		}
		// Also don't let the player use this card if the top card is a Dumpster Dive card
		Card topCard = getServer().getDiscardPile().getCardAt(getServer().getDiscardPile().getCardCount() - 1);
		return !(topCard instanceof CardActionDumpsterDive);
	}
}

```

Then we must register the `CardType`:

```java
@Override
public void onEnable()
{
	CardType.register(
			this, // Provide our ServerMod instance that is associated with the custom card
			CardActionDumpsterDive.class // When registering by class, it must contain a static method called "createType" that returns a CardType
		);
}
```

We can later on get the `CardType` of our custom card like so:

```java
CardType<CardActionDumpsterDive> type = CardType.getByClass(CardActionDumpsterDive.class);

CardActionDumpsterDive ddive = type.createCard(); // Create a brand new Dumpster Dive card
```

To get a clearer idea of what you can make with custom action cards, you can [check out the code for the vanilla action cards](https://github.com/OldManAlpha/Monopoly-Deal/tree/main/server/src/main/java/oldmana/md/server/card/action).


More content to be added soon..