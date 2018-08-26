## created
* name - The name of the item in the listing.

Emitted when a listing has successfully been created.
## removed
* id - The id of the listing.

Emitted when a listing has successfully been removed.

## heartbeat
* bumped - The amount of listings that has been bumped.

Event for when a heartbeat has been successfully sent.

## error
* type - `create` or `remove`. The action that was attempted to do.
* identifier - The name / id of the item / listing that you have tried to create / remove.
* reason - An id or message with the reason for the error.

Emitted when an error occurred while trying to create / remove a listing.

## retry
* name - The name, or id, of the item in the listing.
* retryTime - The `epoch` time for when the listing can be edited (30 minutes after the listing has last been created / edited)

Emitted when an error occurred, and it had to do with a listing trying to be made, but needed to wait because it has recently been created / edited.

## actions
* create - An `array` of listings that are going to be created.
* remove - An `array` of listing ids that are going to be removed.

Emitted when the actions list has been changed (when you add actions / when an action has been made).