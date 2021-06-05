If you would like to, you can write mods for the Monopoly Deal server. At this time, the code for the server is largely undocumented, so it could be difficult to write mods. Additionally, the internal code is very much subject to changes without warning, potentially breaking your mods. With that said, this guide might shed some light on how to get started with modding. **It is assumed in this guide that you have experience with Java and with setting up your workspace.**

# Creating a Basic Mod

Once you have your workspace set up, you should create a class that extends `MDMod`.

```java
package com.example.examplemod;

import oldmana.md.server.MDMod;

public class ExampleMod extends MDMod
{
	public ExampleMod()
	{
		super("Example Mod"); // The superconstructor requires the name of your mod
	}

	@Override
	public void onLoad() // This is where you should do stuff you need to do when your mod loads
	{
		System.out.println("I done did made my Monopoly Deal mod.");
	}
}
```
When you compile, insert the jar into the `mods` folder, you will see that your mod loads and the statement is printed in the console.

## Creating a Custom Deck
Alright, well you probably want to actually do something with your mod. Perhaps you'd like a custom deck with some extra Just Say No cards. In order to do this, you'll need to create a class that extends `VanillaDeck`.

```java
package com.example.examplemod;

import oldmana.md.server.card.action.CardActionJustSayNo;
import oldmana.md.server.card.collection.deck.VanillaDeck;

public class CustomDeck extends VanillaDeck
{
	@Override
	public void createDeck()
	{
		super.createDeck(); // Adds all of the cards from the vanilla deck
		for (int i = 0 ; i < 3 ; i++) // Add 3 extra Just Say No cards into the deck, for a total of 6
		{
			addCard(new CardActionJustSayNo());
		}
	}
}
```

Now in order for the server to recognize this deck, you will need to register a new instance of it when your mod loads.

```java
package com.example.examplemod;

import oldmana.md.server.MDMod;

public class ExampleMod extends MDMod
{
	public ExampleMod()
	{
		super("Example Mod");
	}

	@Override
	public void onLoad()
	{
		getServer().getDeckStacks().put("custom", new CustomDeck()); // The key in the map is the name of the deck
	}
}
```
When you load into the game, you can use the command `setdeck custom` in order to actually swap out the vanilla deck and use your custom deck. A list of registered decks is visible by using the `listdecks` command. It should be noted that if you load in a deck after your mod loads when players have potentially joined the server, you must call `broadcastCardPackets()` in your `DeckStack` instance(which `VanillaDeck` extends).

So all of that is cool, but what if you wanted to either remove or modify the cards that are already in the vanilla deck? Unfortunately, that will require you to build the deck from scratch or manually iterate and remove cards from the vanilla deck, which at best, isn't clean. Refer to the [`VanillaDeck`](https://github.com/OldManAlpha/Monopoly-Deal/blob/main/server/src/oldmana/md/server/card/collection/deck/VanillaDeck.java) class and copy what cards you do and don't want to include in your deck and/or modify. Instead of extending `VanillaDeck`, you'll want to extend its parent, `DeckStack`.

## Creating Custom Property and Rent Cards
One nice thing about having this card game be computerized is that you're not limited to typical restrictions of the card game. It's possible for you to create a wild card with the Brown/Dark Blue/Railroad/Utility colors that's worth 16M if you so pleased. Let's see how that would look in code.

```java
PropertyColor[] colors = new PropertyColor[] {PropertyColor.BROWN, PropertyColor.DARK_BLUE, PropertyColor.RAILROAD, PropertyColor.UTILITY};

CardProperty customProp = new CardProperty(colors, 16, "Strange Wild Card", true);
// The last argument indicates whether or not the card is a base. If a property is a base, 
// it can be used as a foundation for a color set and can be stolen with Sly Deals and Forced 
// Deals. If a card is NOT a base, it cannot be used as a foundation for a color set and
// cannot be stolen with Sly Deals and Forced Deals.
```
It's a similar deal with rent cards. You may have any combination of colors on a rent card.
```java
PropertyColor[] colors = new PropertyColor[] {PropertyColor.BROWN, PropertyColor.MAGENTA, PropertyColor.RED, PropertyColor.GREEN, PropertyColor.RAILROAD};

CardActionRent rent = new CardActionRent(2, colors);
```

**Construction Ongoing...**