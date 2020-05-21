## Item Offers

* Item Offers are a collection of items that Flea market uses for it's main mechanic of selling items.

* All item offers should be located in `config/fleamarket/itemoffers`

* You can have as many items in 1 file, or you can have multiple files containing multiple item offers


## How to

Here we have the default_item_offers.json:

```json
{
  "itemOffers":[
    {
      "item": "minecraft:carpet",
      "damage": 3,
      "amount": 5,
      "uptime": 20,
      "broadcastMsg": "Flea market is offering 3 diamonds for 5 light blue carpets",
      "soldMsg": "You have sold 5 carpets and gained 3 diamonds",
      "rewardCommand": "give %playerName% diamond 3"
    },
    {
      "item": "minecraft:potion",
      "nbt": "{Potion:\"minecraft:night_vision\"}",
      "amount": 2,
      "rewardCommand": "say Thank you %playerName%. You have been rewarded"
    },
    {
      "item": "minecraft:diamond",
      "amount": 30
    },
    {
      "item": "minecraft:iron_sword",
      "amount": 1,
      "nbt": "{ench:[{lvl:5s,id:16s}],RepairCost:1}",
      "broadcastMsg": "Flea market is wanting a sharpness 5 iron sword."
    }
  ]
}
```
<br/>

* To add new item offers to the file, simply add new "item offer" objects into the `"itemOffers"` array. That's this thing here `"itemOffers":[`

* Each item offer **needs** an `"item"` key & an `"amount"` key. If it does not have these, it will not be included in the item offer list

* Whilst you don't need `"nbt"` or `"damage"` key, it is best to have these fields if you want to include specific items in your list.

* Finally, the rest of the fields that you see above can be optional if you are feeling lazy. These values will fallback onto a default list, that can be found in the `fleamarket.cfg` file.

### Default Item fields


```
        # [placeholders: %item%, %amount%]
        S:defaultBroadcast=Flea market is buying %amount% %item%

        # [placeholders: %playerName%]
        S:defaultReward=/give %playerName% dirt 2

        # [placeholders: %item%, %amount%, %playerName%]
        S:defaultSoldMessage=%playerName%, you have sold %amount% %item% to Flea Market

        # How long (in minutes) the item will be up for sale
        # Min: 0
        # Max: 1000
        I:defaultUptime=20
```

Whilst there are placeholders to fill in the gaps, there can and will be exceptions. There's nothing much I can do, unless I customise the code to work with mods and their custom uses of naming items. I won't be doing this for obvious reasons.

