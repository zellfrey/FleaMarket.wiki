## Shop Signs

* Shop signs are physical flea market "nodes"/"points" that allow players to sell their items to flea market.

* All shop sign data can be located in `config/fleamarket/data/shopsigns.json`. This file merely stores the location of the sign & who created it

* Shop signs do not replace any commands, their functionality is to only imitate the commands that are available in Flea Market.


## Creating a Shop Sign

In order to start the creation of shop signs, `"Physical shop sign"=true` must be set to true. By default this is set to false. Flea Market is optimised in a way that when this feature is disabled, events are disabled that relate to shop sign interaction, e.g events listening for when a player breaks a sign.



* To create a Shop sign the player _must_ be opped. Secondly, the sign will only be registered to Flea Market when the first line of text on the sign contains `[FLEAMARKET]`. This is case-sensitive.
* After exiting the sign editing GUI, the opped player can then shift-left click the sign for it to be registered.


![Text needed for creating a Shop Sign](https://i.imgur.com/VYbNb9V.png)

* Once registered, a message will be sent to the player telling them that the sign has been successfully registered.
* If a sign has already been registered to Flea Market, the player will be notified.


***
The registered sign data will be stored in the Flea Market config folder under the data folder in the format shown below.
```json
[
  {
    "creator": "Beardedflea",
    "dim": 0,
    "x": -282,
    "y": 69,
    "z": 181
  }
]
```
<br/>


## Interacting with a Shop Sign

In order to start the creation of shop signs, `"Physical shop sign"=true` must be set to true. By default this is set to false. Flea Market is optimised in a way that when this feature is disabled, events are disabled that relate to shop sign interaction, e.g events listening for when a player breaks a sign.

