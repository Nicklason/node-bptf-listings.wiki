# ready
Used to determine if you have successfully initialized the module, can be ignored.

# listings
An `array` of listings, it is the raw response from [/api/classifieds/listings](https://backpack.tf/api/docs/my_listings). It contains your listings after initialization, and will continue to stay updated (as long as you create / remove listings).

# cap
Your listing cap, it is the max amount of listings that you can have at any given moment. You can get more by [donating](https://backpack.tf/donate) or get it doubled with [premium](https://backpack.tf/premium/subscribe).

# promotesRemaining
The amount of promoted listings that you have remaining, this module does not (currently) support that because you can't use their APIs to do that.

# actions
An `object` containing two arrays for listings that are going to be created (`create`), and listings that are requested to be removed (`remove`).