# Registering a Hidden Block or Item using Data Packs
If you want to add item cloaking to your mod using Data Packs, the process is much simpler than using the [API](https://github.com/Vortianski/Epiphany/wiki/Epiphany-API-%7C-Hidden-Items). However, it does come with some limitations. In certain situations, the default item cloak settings provided by Data Packs may not be sufficient, meaning you might still need to rely on the API for more advanced control. 

# Registering Block Epiphany
Location: `data/<modid>/block_cloaks/fileName.json`

```json
{
  "block": "minecraft:diamond_block",
  "cloak_block": "minecraft:emerald_block",
  "indestructible": false,
  "model_state": "mask",
  "name_state": "disguise",
  "sound_state": "mask",
  "loot_state": "mask",
  "loot_tables": [
    "minecraft:iron_block",
    "minecraft:gold_block"
  ],
  "provider": "epiphany:advancement",
  "provider_data": {
    "advancement": "minecraft:story/mine_diamond"
  }
}
```

# Registering Item Epiphany
Location: `data/<modid>/item_cloaks/fileName.json`
 
```json
{
  "item": "minecraft:dirt",
  "cloak_item": "minecraft:golden_sword",
  "model_state": "disguise",
  "name_state": "disguise",
  "registry_name_state": "disguise",
  "function_state": "disguise",
  "provider": "epiphany:advancement",
  "provider_data": {
    "advancement": "minecraft:story/mine_diamond"
  }
}
```

# Built-in Providers
1) Advancement provider: `epiphany:advancement` <br>
Disables cloaking if player has defined advancement completed <br>
Usage:
```json
"provider": "epiphany:advancement",
"provider_data": {
  "advancement": "<advancement_location>"
}
```

2) Equipment provider: `epiphany:equipment` <br>
Disables cloaking if player has defined items equipped <br>
Usage:
```json
"provider": "epiphany:advancement",
"provider_data": {
  "head": "<modid>:<item_name>",
  "chest": "<modid>:<item_name>",
  "legs": "<modid>:<item_name>",
  "feet": "<modid>:<item_name>",
  "offhand": "<modid>:<item_name>",
  "mainhand": "<modid>:<item_name>",
}
```