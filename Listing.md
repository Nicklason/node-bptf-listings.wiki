A listing consists of the following:

* intent - What type of listing you want to create, `0` for buying and `1` for selling.
* id - If you are selling, this is the assetid of the item you want to list.
* item - If you are buying, this is an item object
  * defindex - Required `integer`. Can be found in the schema.
  * quality - Optional. Id of the quality of the item (default = `6`, Unique)
  * craftable - Optional. A `boolean` for the craft state of the item (default = `true`)
  * killstreak - Optional `integer`. `0` = Not killstreak, `1` = Killstreak, `2` = Specialized Killstreak, `3` = Professional Killstreak (default = `0`)
  * australium - Optional, a `boolean`. `true` for Australium and `false` for not (default = `false`).
  * effect - Optional `integer`. This is the id of the effect that you want the item in the listing to have.
* offers - Set to `0` to only accept Steam friend requests.
* promote - Optional. Set to `1` to promote this listing. You must have promote listings (and therefore be Premium), otherwise it is ignored. Only supported by sell listings.
* buyout - Set to `0` to allow negotiation.
* details - Listing comment. Limited to 200 characters.
* currencies - Required, an object with `metal` and `keys`.
  * keys - Optional `integer`. How many keys you want to buy / sell the item for.
  * metal - Optional `decimal`. How much refined you want to buy / sell the item for (`0`, `0.05`, `0.11`, `0.16` and so on).

Only applies to the `createListing` and `createListings` methods.

Does not work with unusual effects and decorated items / warpaints. You can make sell listings though.