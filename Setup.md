# Pre-setup
In order to use the module, you need find your backpack.tf access token. To get it, go to [https://backpack.tf/connections](https://backpack.tf/connections) and copy your token, or create a new one if you havn't.

You will also need to get your api key from Steam, you can find it [here](http://steamcommunity.com/dev/apikey).

The access token is needed in order to get, create, and remove your listings. Your steam api key is used to get the schema.

# Initialization
Before you can use the create / remove methods, you have to initialize the module. This requests the list of listings that you currently have, and it also initializes the [tf2-items](https://github.com/Nicklason/node-tf2-items) module. This is needed in order to get the schema, which is used to generate names with.