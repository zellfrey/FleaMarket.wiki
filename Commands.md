# Player commands

Player commands all stem from `/fleamarket <arg>`. The following aliases are valid; `/fm`, `/fleamkt`
Currently no permissions have been implemented.

### `/fm help`
* Shows the list of commands available from flea market for normal players. Also shows a small description of each command

###  `/fm check`

* Checks whether or not an item is currently up on offer. This uses the `"broadcastMsg"` string from the current Item offer

### `/fm sell`
* Currently the only method to sell items to Flea market.(In future I may implement a sign store option). The player just needs to have the desired item in their inventory. Flea market isn't concerned whether you have it in your hand or not.

* Server admins, if you have `"Debug mode"=true` in the config. `/fm sell` will print a log in the console of items contained in the player's inventory. It's not pretty and can be overwhelming, but it should give sufficient information on items
<br/>

---

<br/>

# Operator commands

Operator commands all stem from `/opfleamarket <arg>`. The following aliases are valid; `/opfm`, `/opfleamkt`
Currently no permissions have been implemented.

### `/opfm help`
* Shows the list of commands available from flea market for opped players. Also shows a small description of each command


### `/opfm start`
* Flea market does not start automatically when a fresh install is added. Server admins will need to manually trigger the cycle using this command.

### `/opfm pause`
* Pauses the item offer cycle. Flea market will mention this in console every minute, just in case one forgot that the cycle is paused; `[fleamarket]: Item offer cycle is paused!`

### `/opfm skip`
* If for some reason you don't like the current item offer. This command allows you to move onto the next item that is in the queue.

### `/opfm reload`
* Reloads the `itemoffers` folder creating a new list of itemOffers. If an item is currently on offer, this will not be affected.
* Currently this is the only method of reloading anything in the mod. More options should be coming in the future

