When you create a deck with the `createdeck` command, you can find json data file for the deck in the `decks` folder in your server directory.

Currently, this is the format for the file:
````json5
{
  "version": 1, // The version of the file, do not touch unless you know what you're doing
  "cards": [
    // Array of all cards in the deck
  ]
}
````

Let's take a look at what the Debt Collector looks like in the `cards` array in a vanilla deck.

````json5
"cards": [
  {
    "type": "debtCollector", // The type of the card, typically the name of the card but in camelCase.
    "amount": 3 // The amount of this card in the deck
  }
]
````
As you can see, there is very little information here describing the Debt Collector, only the type and how many there are in the deck. There is default information about all card types stored internally in the code, so all the information about a Debt Collector can be extrapolated from that. However, if you wish, you can deviate from the defaults and modify many attributes of the card. Here are the available attributes:

````json5
{
  "type": "debtCollector",
  "amount": 3,
  "value": 10,
  "name": "Crazy Debt Collector", // The name of the card when hovered over in-game
  "description": "The only thing really crazy about this Debt Collector is that it's worth 10M.", // The description of the card that shows when hovered over in-game
  "displayName": ["CRAZY", "DEBT", "COLLECTOR"], // The lines of the name shown on the graphics of the card
  "fontSize": 6, // The font size of the display name
  "displayOffsetY": -1, // The y offset of the display name
  "clearsRevocableCards": false, // Whether the card should remove the ability to undo any previously played cards when played, this is unchanged from typical Debt Collector behavior-- Debt Collectors clear revocable cards after a player is selected, which cannot be changed
  "revocable": true // Whether the card should be revocable, this is unchanged from typical Debt Collector behavior
}
````

Property cards have a couple special fields:
````json5
{
  "type": "property",
  "amount": 1,
  "value": 3,
  "name": "Kentucky Avenue",
  "colors": ["Red"], // An array of the colors of the card
  "base": true // Whether the card can be used a foundation for a color
}
````

Rent cards also contain the `colors` field like property cards. Rent cards ignore the `name` field as their name is set dynamically.

````json5
{
  "type": "rent",
  "amount": 1,
  "value": 1,
  "colors": ["Green", "Dark Blue"],
}
````
