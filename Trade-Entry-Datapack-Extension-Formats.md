NFF: Girls' trade system is extendable by datapack. The following are the data format:

## Trade Entry Collections
The "Trade Entry Collection" is a set of trade entries. Trade Entry Collections are **not** specific for mobs. They're just collections of entries. Methods to define or extend Trade Entry Collections are described in sections below.

Each entry collection has a `ResourceLocation` as key for identification. This key is separated with the entity type key. Note that this key is **just an identifier** and doesn't mean anything. However, each entity type will have a collection with identical key standing for the entity type's unique trade entry collection.

In the Trade Entry Collection, each trade entry's trader level requirement is defined (1-5 in *NFF: Girls*).

## Mapping mobs with entry collections

To define which collections a mob should use, go to `data/nffgirls/trades/trade_registry.json`. An entry of this registry is like:
```
{
    "key": "nffgirls:hmag_zombie_girl",
    "collections": ["nffgirls:hmag_zombie_girl", "nffgirls:common_undead"]
}
```
This means the mob type `"nffgirls:hmag_zombie_girl"` should use a combination of entry collections `"nffgirls:hmag_zombie_girl"` and `"nffgirls:common_undead"`.

To extend more collections, just add a datapack with another `data/nffgirls/trades/trade_registry.json`, and add for example: 
```
{
    "key": "nffgirls:hmag_zombie_girl",
    "collections": ["some_mod:some_collection"]
}
```
Then `"nffgirls:hmag_zombie_girl"` will use the new collection `"some_mod:some_collection"` in addition to the two collections above.

It's safe to add unexisting collections, and they'll simply be ignored. Removal of existing collections is not supported.

Note that the path is always `data/nffgirls/trades/trade_registry.json`, and the namespace is always `nffgirls` but not your own mod ID if you're creating an extension mod.

## Defining and extending new collections

To define new collections, create a new `json` with path: `data/{mod_id}/trades/{path}.json`. This will create a new "Trade Entry Collection" with key `"{mod_id}:{path}"`.

To extend existing collections, create a `json` with the same name as your target collection. For example, `data/{mod_id}/trades/{path}.json` will extend collection `"{mod_id}:{path}"`. If multiple mods and datapacks are defining/extending a same collection, all added entries will be merged together.

## Adding entries

*NFF: Girls* has a special format for adding entries in `json`s. Each `json` should be a json array, and each element represents an "action", and must have an `action` field with a String value standing for a specific action. Available actions are described below. (In this section, we use "element" for each element of the `json` i.e. a description of an "action".)

An "action" stands for either: (a) Changing parameters, or (b) Adding an entry.

### Common data structures

#### Amount Range

An "Amount Range" defines a range of integers for amount. When a mob's trade list is generated from this trade entry, the amount will be randomly picked from this range. 

To define a range, you can use either a single integer value or a two-element array. 

* A two-element array defines a range including borders. E.g. `"amount": [3, 5]` means a range of {3, 4, 5}.

* A single integer means a single value. E.g. `"amount": 1` is the same as `"amount": [1, 1]`.

#### Item

Representing an `ItemStack` or a set of `ItemStack`s. This field accepts String, JSON Object and JSON Array.

* A String stands for default `ItemStack` of the item with the string as the registry key. 

* A JSON Object stands for a non-default `ItemStack` using vanilla format.

* A JSON Array stands for a set of `ItemStack`s. In this case, when generating a mob's trade list, it will randomly pick one item in this set. All elements in this JSON Array should be either String (for default item) or JSON Object (for non-default `ItemStack`).

#### Single Item

Representing a single `ItemStack`. The format is same as Item, but not supporting JSON Array.

#### Enchantment

Representing an enchantment of a level. Now it supports only a single enchantment of a single level. It should be a JSON Object with: 

* `"key"` (String, required): The registry key of the enchantment.

* `"level"` (int, optional): The enchantment level. Default is **the enchantment's max level**.

Note: it can **not** be simplified as a String if `"level"` is absent.

### Parameters

Parameter-setting actions include: `"settings"`, `"reset"`, `"link"` and `"attach"`.

To modify parameters, add an element:
```
    {
      "action": "settings",
      "{field}": {value}
      ...
    }
```
`"settings"`: Meaning this element is for setting parameters. In the "settings" element, the following 4 fields are accepted:

* `"level"`(int): To set that the following trade entries should require the given merchant level. In *NFF: Girls* it should be 1-5. Default is 1.

* `"currency"`(Single Item): To set the currency which following trade entries should use. It should be an item registry key, or vanilla `ItemStack` json format for non-default `ItemStack`s. Default values: `"nffgirls:evil_gem"` for predefined *NFF: Girls* trade collections, and `"minecraft:emerald"` for custom-defined collections. To check if a collection is predefined, check the corresponding mod's trade registry in the source java code (usually in `{root_package}.registry.{ModName}Trades.java`), and it's predefined if present in the java code. 

* `"poisson"`(boolean): To set the random probability distribution of the following trade entries' item amounts. `true` stands for using Poisson distribution, and `false` stands for uniform distribution. Default is `false`.

* `"p"`(double): To set the p parameter of the Poisson distribution (0-1). Default is 0.5.

`"reset"`: To reset all 4 parameters above to default values.

`"link"` and `"attach"` (identical): The value should be a key of another collection, meaning this collection should include the given collection.

### Entry definitions

Currently, to define entries, the following actions are available: `"buy"`, `"sell"`, `convert`, `enchantmentBook`. Other types of entries can only be added through java code.

#### Common fields

The following fields are common for all actions:

* `"level"` (int, optional): If present, the required trader level should be this value. Otherwise it will use the value in the latest `"setting"` action.

* `"currency"` (Single Item, optional): If present, the currency should be this item. Otherwise it will use the value in the latest `"setting"` action.

* `"maxUses"` (int, optional): The maximum trading amounts before restocking. Default is 12.

* `"weight"` (double, optional): The probability weight of picking this trade entry in all entries for this mob when generating a specific mob's trade list. Default is 1.

#### `"buy"`

The `"buy"` action adds an entry in which the mob buys some items from player, and provides currency to player.

* `"item"` (Item, required): The item the mob should buy (i.e. the player should provide).

* `"price"` (Amount Range, optional): The price of the trade (i.e. amount of currency player should receive for each trading action). Default is 1.

* `"amount"` (Amount Range, optional): The item amount to buy (i.e. amount of item player should provide for each trading action). Default is 1.

#### `"sell"`

The `"sell"` action adds an entry in which the mob sells some items to player, and receives currency from player.

* `"item"` (Item, required): The item the mob should sell (i.e. the player should receive).

* `"price"` (Amount Range, optional): The price of the trade (i.e. amount of currency player should provide for each trading action). Default is 1.

* `"amount"` (Amount Range, optional): The item amount to sell (i.e. amount of item player should receive for each trading action). Default is 1.

#### `"convert"`

The `"convert"` action adds an entry in which the mob receives some currency and converts some items to another, just like vanilla villager cooking meat and fish. Note that `"convert"` only supports Single Items but not arrays.

* `"item"` (Single Item, required): The item player provides for conversion.

* `"result"` (Single Item, required): The item player should receive.

* `"price"` (Amount Range, optional): The price for each conversion (i.e. amount of currency player should provide for each trading action). Default is 1.

* `"amount"` (Amount Range, optional): The item amount for each conversion. Default is 1.

#### `"enchantmentBook"`

The `"enchantmentBook"` action adds an entry in which the mob receives some currency and converts a vanilla Book to an Enchantment Book. Now it only supports a specific single enchantment and level.

* `"enchantment"` (Enchantment, required): The enchantment it should provide.

* `"price"` (Amount Range, optional): The price for each enchanting (i.e. amount of currency player should provide for each trading action). Default is 1.
