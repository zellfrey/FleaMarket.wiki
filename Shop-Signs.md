## Shop Signs

* Shop signs are physical flea market "nodes"/"points" that allow players to sell their items to flea market.

* All shop sign data can be located in `config/fleamarket/data/shopsigns.json`. This file merely stores the location of the sign & who created it

* Shop signs do not replace any commands, their functionality is to only imitate the commands that are available in Flea Market.


## Creating a Shop Sign

In order to start the creation of shop signs, `"Physical shop sign"=true` must be set to true. By default this is set to false. Flea Market is optimised in a way that when this feature is disabled, events are disabled that relate to shop sign interaction, e.g events listening for when a player breaks a sign.



* To create a Shop sign the player _must_ be opped. Secondly, the sign will only be registered to Flea Market when the first line of text on the sign contains `[FLEAMARKET]`. This is case-sensitive.
* After exiting the sign editing GUI, the opped player can then shift-left click the sign for it to be registered.
(If I have the motivation I will try to make this better by having flea market detect when the user has exited the sign editing GUI)


![Text needed for creating a Shop Sign](https://i.imgur.com/VYbNb9V.png)

* Once registered, a message will be sent to the player telling them that the sign has been successfully registered.
* If a sign has already been registered to Flea Market, the player will be notified.

An example of a registered sign:

![Registered sign, sale interval message](https://i.imgur.com/J8Jo0iO.png)

* An example of a current item offer displayed on a shop sign. The mod will try it's best to fit the display name on the sign. It will allow 15 characters (including spaces) on each line for a total of 30 characters.

![Shop sign displaying a current item offer](https://i.imgur.com/sNGZMMa.png)

* Finally, to remove a registered sign an opped player needs only to destroy the shop sign. Only opped players can destroy the sign, if a normal player tries to destroy it, the event will be cancelled.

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

* As stated on the wiki home page, when shop signs are enabled the commands `/fm sell` & `fm check` will be "disabled".

* Executing the disabled commands will notify the player that the server is using shop signs.

* Right clicking a shop sign will mimic `/fm check` which will tell the player the current item offer message.(This can also help clear up any mistakes Flea Market has made when displaying the current item offer on a shop sign)
* Shift-right clicking a shop sign will mimic `/fm sell`. This will check the player's inventory to see if they have the required items to sell to Flea Market

