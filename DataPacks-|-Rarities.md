# Working with Custom Rarities
If your mod has items that you want to give custom rarity to, you can either use DataPacks or Epiphany API. Using API allows you to work with rarities more freely and access more configuration options. Registering a custom rarity does not require modification of existing Item classes

Rarity itself consists of 5 parameters:
1. RarityNameProvider - this is used to provide name for your custom rarity, when building it you can provide a literal or translatable component
2. BackgroundBuilder - this is used to render a custom background for your item in inventory
3. NameParser - this is used to apply color or formatting effects to item name that has this rarity
4. RarityTooltipProvider - this is used to provide tooltip part of rarity
5. GroundRenderer - this is used to render custom effects when item is on the ground (rendered with ground display context)

**All of them are optional so you can use only those parameters that you need.**

## How to link custom rarity to your Item
Location: `data/<modid>/rarities/fileName.json`. <br>
Example file:
```json
{
  "item": "minecraft:dirt",
  "name_parser": "epiphany:single_color_parser",
  "name_parser_data": {
    "r": 255,
    "g": 0,
    "b": 128,
    "a": 255
  },
  "background_builder": "epiphany:solid_color",
  "background_builder_data": {
    "r": 0,
    "g": 128,
    "b": 255,
    "a": 200
  },
  "ground_renderer": "epiphany:rays",
  "ground_renderer_data": {
    "r": 255,
    "g": 255,
    "b": 0,
    "a": 255,
    "speed": 0.5,
    "dX": 0,
    "dY": 0,
    "dZ": 0,
    "scale": 1.0,
    "amount": 50
  },
  "rarity_name_provider": "epiphany:single_color",
  "rarity_name_data": {
    "rarity_registry_name": "rarity.epiphany.legendary",
    "r": 255,
    "g": 200,
    "b": 50,
    "a": 255
  },
  "rarity_tooltip_provider": "epiphany:default",
  "rarity_tooltip_data": {},
  "link_to_item": true
}
```
All Built-In parameters are optional and you can skip them to provide default values. 
<details>
<summary>Built-In parameters</summary>

1. NameParsers <br>
Used to modify the item name’s appearance (color, formatting, effects). <br>

1.1. **SingleColorNameParser** <br>
Applies a single RGBA color to the item name. <br>
Example JSON implementation:
```json
{
  "name_parser": "epiphany:single_color_parser",
  "name_parser_data": {
    "r": 255,
    "g": 128,
    "b": 128,
    "a": 255
  }
}
```
1.2. **CycledColorParser** <br>
Cycles through multiple colors over time, creating a dynamic gradient effect. <br>
Example JSON:
```json
{
  "name_parser": "epiphany:cycled_color_parser",
  "name_parser_data": {
    "colors": [16711680, 65280, 255]
  }
}
```


2. BackgroundBuilders <br>
Used to render custom backgrounds behind the item in the inventory <br>

2.1. **SolidColorBackgroundBuilder** <br>
Flat solid color background. <br>
Example JSON:
```json
{
  "background_builder": "epiphany:solid_color",
  "background_builder_data": {
    "r": 255,
    "g": 0,
    "b": 0,
    "a": 100
  }
}
```

2.2. **SolidColorImageBackgroundBuilder** <br>
Solid color background with a texture overlay. <br>
Example JSON:
```json
{
  "background_builder": "epiphany:solid_color_image",
  "background_builder_data": {
    "r": 255,
    "g": 0,
    "b": 0,
    "a": 100,
    "image": "epiphany:textures/misc/white.png"
  }
}
```

2.3. **MultiColorBackgroundBuilder** <br>
Gradient between two RGBA colors. <br>
Example JSON:
```json
{
  "background_builder": "epiphany:multi_color",
  "background_builder_data": {
    "r1": 255, "g1": 0, "b1": 0, "a1": 255,
    "r2": 0, "g2": 0, "b2": 255, "a2": 255
  }
}
```

2.4. **MultiColoredImageBackgroundBuilder** <br>
Gradient with two RGBA colors applied to a texture. <br>
Example JSON:
```json
{
  "background_builder": "epiphany:multi_color_image",
  "background_builder_data": {
    "r1": 255, "g1": 0, "b1": 0, "a1": 255,
    "r2": 0, "g2": 0, "b2": 255, "a2": 255,
    "image": "epiphany:textures/misc/white.png"
  }
}
```

3. GroundRenderer <br>
Used to render special effects when items are on the ground. <br>

3.1. **RaysGroundRenderer** <br>
Animated rays effect around the item. <br>
Example JSON:
```json
{
  "ground_renderer": "epiphany:rays",
  "ground_renderer_data": {
    "r": 255, "g": 255, "b": 0, "a": 255,
    "speed": 0.5,
    "dX": 0, "dY": 0, "dZ": 0,
    "scale": 1.0,
    "amount": 50
  }
}
```

4. RarityNameProvider <br>
Used to provide the rarity name for tooltips.

4.1. **SingleColorRarityNameProvider** <br>
Displays the rarity name in a single RGBA color. <br>
Example JSON:
```json
{
  "rarity_name_provider": "epiphany:single_color",
  "rarity_name_data": {
    "rarity_registry_name": "rarity.epiphany.legendary",
    "r": 255, "g": 200, "b": 50, "a": 255
  }
}
```

4.2. **CycledColorsRarityNameProvider** <br>
Displays the rarity name cycling through multiple colors. <br>
Example JSON:
```json
{
  "rarity_name_provider": "epiphany:cycled_color",
  "rarity_name_data": {
    "rarity_registry_name": "rarity.epiphany.legendary",
    "colors": [16711680, 65280, 255]
  }
}
```

5. RarityTooltipProvider <br>
Used to provide tooltip content for the rarity. <br>

5.1. **DefaultRarityTooltipProvider** <br>
Standard tooltip using the rarity name. <br>
Example JSON:
```json
{
  "rarity_tooltip_provider": "epiphany:default",
  "rarity_tooltip_data": {}
}
```

</details>