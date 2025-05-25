NFF: Girls' trade system is extendable by datapack. The following are the data format:

## Trade Entry Collections
The "Trade Entry Collection" is a set of trade entries, in which the level of each entry is defined. Trade Entry Collections are **not** specific for mobs. They're just collections of entries. Method to define or extend Trade Entry Collections are described in the xxx section.

Each entry collection has a `ResourceLocation` as key for identification. This key is separated with the entity type key. Note that this key is **just an identifier** and doesn't mean anything. However, each entity type will have a collection with identical key standing for the entity type's unique trade entry collection.

## Mapping mobs to entry collections
To define which collections a mob should use, go to `data/nffgirls/trades/trade_registry.json`. An entry of this registry is like:
```
{
    "key": "nffgirls:hmag_zombie_girl",
    "collections": ["nffgirls:hmag_zombie_girl", "nffgirls:common_undead"]
}
```
This means the mob type `"nffgirls:hmag_zombie_girl"` should use a combination of entry collections `"nffgirls:hmag_zombie_girl"` and `"nffgirls:common_undead"`.

To extend more collections, just add a datapack with `data/nffgirls/trades/trade_registry.json`, and add for example: 
```
{
    "key": "nffgirls:hmag_zombie_girl",
    "collections": ["some_mod:some_collection"]
}
```
Then `"nffgirls:hmag_zombie_girl"`