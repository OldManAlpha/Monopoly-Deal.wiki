### **This guide is incomplete.**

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

## Listening to Events

You may listen to a variety of game events, found in [this package](https://github.com/OldManAlpha/Monopoly-Deal/tree/main/server/src/main/java/oldmana/md/server/event). In order to create a listener for events, you must have a class implement `MDEventListener`. Then you can add methods to that class that take the event you want to listen to as the parameter and also tag the method with the `EventHandler` annotation.

```java
public class ExampleMod extends MDMod implements MDEventListener
{
	public ExampleMod()
	{
		super("Example Mod");
	}
	
	@Override
	public void onLoad()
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

In the game, each different type of card has a `CardType` associated with it that may be used to retrieve general information about the type and construct them. For the vanilla cards, they are all statically accessible in the `CardType` class. As an example, let's make it so when you draw from the deck, you are given a new It's My Birthday card into your hand if your bank is empty.

```java
@EventHandler
public void onDeckDraw(DeckDrawEvent event)
{
	Player player = event.getPlayer();
	if (player.getBank().isEmpty())
	{
		CardActionItsMyBirthday birthday = CardType.ITS_MY_BIRTHDAY.createCard();
		birthday.transfer(player.getHand());
	}
}
```


## Creating a Custom Action Card
Creating your own action cards can add a lot of flavor to Monopoly Deal that you've been looking for. In order to create your own action card, you must create a class that extends `CardAction`. In this example, I'll be creating a card which rents all other players in the game for 5M when played.

```java
package com.example.examplemod;

import oldmana.md.server.Player;
import oldmana.md.server.card.CardAction;
import oldmana.md.server.card.CardTemplate;
import oldmana.md.server.card.CardType;
import oldmana.md.server.state.ActionStateRent;

public class CardActionProDebtCollector extends CardAction
{
	// This method will be invoked internally. It can have any access modifier, but private is recommended.
	private static CardType<CardActionProDebtCollector> createType()
	{
		CardType<CardActionProDebtCollector> type =
				new CardType<CardActionProDebtCollector>(CardActionProDebtCollector.class, // 1st arg: This class type
						"Pro Debt Collector", // 2nd arg: Name of the card
						"PDC" // Varargs: Aliases of the card
				);
		CardTemplate template = type.getDefaultTemplate(); // Get the current default template. Before modifying values, this is a copy of the parent's template.
		template.put("value", 4); // Value of card
		template.put("name", "Pro Debt Collector"); // Name of card
		template.putStrings("displayName", "PRO DEBT", "COLLECTOR"); // The lines of the card name in-game
		template.put("fontSize", 6); // The font size of the name in-game
		template.put("displayOffsetY", 1); // Vertical offset of the name in-game
		template.putStrings("description", "Charge 5M against all players."); // The tooltip description of the card. Useful to let a player know what your card does.
		template.put("revocable", false); // If a card is revocable, the player may undo the card. This generally should not be the case with action cards.
		template.put("clearsRevocableCards", true); // If a card clears revocable cards, it disallows any previous cards played during the turn to be undone.
		type.setDefaultTemplate(template); // Apply the default template
		return type;
	}
	
	@Override
	public void playCard(Player player)
	{
		ActionStateRent rent = new ActionStateRent(player, getServer().getPlayersExcluding(player), 5);
		// First argument indicates the renter
		// Second argument is a List of players being rented. We're getting all players excluding the renter here.
		// Third argument is the amount each player is being charged
		
		getServer().getGameState().setActionState(rent); // Set the current action state to the rent state
	}
}
```

Then we must register the card type:

```java
@Override
public void onLoad()
{
	// When registering by class type, the class MUST contain a static method named "createType" that returns
	// a CardType.
	CardRegistry.registerCardType(CardActionProDebtCollector.class);
}
```

We can later on get the `CardType` of our custom card like so:

```java
CardType<CardActionProDebtCollector> type = CardRegistry.getTypeByClass(CardActionProDebtCollector.class);

CardActionProDebtCollector pdc = type.createCard(); // Create a brand new Pro Debt Collector
```