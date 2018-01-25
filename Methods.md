## Constructor(options)
* options - Optional, but recommended to use.
  * token - Your backpack.tf access token.
  * key - Your steam api key.
  * retryTime - Time to wait before trying to do a request again in milliseconds (default = 2000).
  * waitTime - Time to wait before creating and removing listings in milliseconds (default = 1000).

Constructs a new instance of `bptf-listings`.
## init([callback])
* callback - Required, use it to determine if you can use the module to its fullest.
  * err - If an error occurred, this is an `Error` object, otherwise `null`. Will return an error if it did not finish successfully.

It is required to call this (and finish successfully) to be able to use the create / remove methods.
## getListings(callback)
* callback - Required
  * err - If an error occurred, this is an `Error` object, otherwise `null`. Will return an error if it did not finish successfully.
  * response - The raw response from the api endpoint associated with the request.

Get your listings from backpack.tf
## createListings(listings [, forceUpdate])
* listings - Required, an `array` of [listings](https://github.com/Nicklason/node-bptf-listings/wiki/Listings).
* forceUpdate - Optional `boolean`. The module will look for a listing that matches the intent and item / id and remove it if it found one. Will not remove the listing if the found one is more than 30 minutes old (then we can just relist it).

Create listings and force existing ones to update if wanted.

## createListing(listing [, forceUpdate])
* listing - Required, a [listing](https://github.com/Nicklason/node-bptf-listings/wiki/Listings).
* forceUpdate - Optional `boolean`. The module will look for a listing that matches the intent and item / id and remove it if it found one. Will not remove the listing if the found one is more than 30 minutes old (then we can just relist it).

## removeListings(ids)
* ids - An `array` of listing ids to remove.

## removeListing(id)
* id - An single listing id to remove.