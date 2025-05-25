NFF: Girls' trade system is extendable by datapack. The following are the data format:

## Trade Entry Collections
The "Trade Entry Collection" is a set of trade entries, in which the level of each entry is defined. Trade Entry Collections are **not** specific for mobs. They're just collections of entries. Method to define or extend Trade Entry Collections are described in sections below.

Each entry collection has a `ResourceLocation` as key for identification. This key is separated with the entity type key. Note that this key is **just an identifier** and doesn't mean anything. However, each entity type will have a collection with identical key standing for the entity type's unique trade entry collection.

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

It's safe to add unexisting collections, and they'll just be ignored. 

## Defining and extending new collections

To define new collections, just create a new `json` with path: `data/{mod_id}/trades/{path}.json`. This will create a new "Trade Entry Collection" with key `"{mod_id}:{path}"`.

To extend existing collections, create a `json` with the same name as your target collection. For example, `data/{mod_id}/trades/{path}.json` will extend collection `"{mod_id}:{path}"`. If multiple mods and datapacks are defining/extending a same collection, all added entries will be merged together.

## Adding entries

*NFF: Girls* has a special format for adding entries in `json`s. Each `json` should be a json array, and each element represents an "action", and must have an `action` field with a String value standing for a specific action. Available actions are described below. (In this section, we use "element" for each element of the `json` i.e. a description of an "action".)

An "action" stands for either: (a) Changing parameters, or (b) Adding an entry.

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

* `"level"`(int): To set that the following trade entries should require the given merchant level. In *NFF: Girls* it should be 1-5. 1 by default.

* `"currency"`(Item/ItemStack): To set the currency which following trade entries should use. It should be an item registry key, or vanilla `ItemStack` json format for non-default `ItemStack`s. Default values: for predefined *NFF: Girls* trade collections it's `"nffgirls:evil_gem"`, and for custom-defined collections it's `"minecraft:emerald"`. To check if a collection is predefined, check the corresponding mod's trade registry in the source java code (usually in `{root_package}.registry.{ModName}Trades.java`), and it's predefined if present in the java code. 

* `"poisson"`(boolean): To set the random probability distribution of the following trade entries' item amounts. `true` stands for using Poisson distribution, and `false` stands for uniform distribution. False by default.

* `"p"`(double): To set the p parameter of the Poisson distribution (0-1). 0.5 by default.

`"reset"`: To reset all 4 parameters above to default values.

`"link"` and `"attach"` (identical): The value should be a key of another collection, meaning this collection should include the given collection.

### Entry definitions

Currently, to define entries, the following actions are available: `"buy"`, `"sell"`, `convert`, `enchantmentBook`.

#### Common fields

The following fields are common for all actions:

* `"level"` (int, optional): If present, the required trader level should be this value. Otherwise it will use the value in the latest `"setting"` action.

* `"currency"` (Item/ItemStack, optional): If present, the currency should be this item. Otherwise it will use the value in the latest `"setting"` action.

* `"maxUses"` (int, optional): The maximum trading amounts before restocking. If absent it's 12.

* `"weight"` (double, optional): The probability weight of picking this trade entry in all entries for this mob when generating a specific mob's trade list. If absent it's 1.

#### `"buy"`

(Under Construction)