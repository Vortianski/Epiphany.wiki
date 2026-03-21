# Working with Custom Rarities
If your mod has items that you want to give custom rarity to, you can either use DataPacks or Epiphany API. Using API allows you to work with rarities more freely and access more configuration options. Registering a custom rarity does not require modification of existing Item classes

Rarity itself consists of 5 parameters:
1. RarityNameProvider - this is used to provide name for your custom rarity, when building it you can provide a literal or translatable component
2. BackgroundBuilder - this is used to render a custom background for your item in inventory
3. NameParser - this is used to apply color or formatting effects to item name that has this rarity
4. RarityTooltipProvider - this is used to provide tooltip part of rarity
5. GroundRenderer - this is used to render custom effects when item is on the ground (rendered with ground display context)

**All of them are optional so you can use only those parameters that you need. All of these classes are client side so you can only access client-side variables here.**

## How to link custom rarity to your Item
You can make a static variable with your rarity and use it multiple times, or make a new one every time. There are 2 ways to build one:

A) Using Builder:
```java
Rarity rarity = Rarity.builder()
        .rarityNameProvider(new SingleColorRarityNameProvider(
                Component.literal("Legendary"),
                255, 165, 0, 255
        ))
        .backgroundBuilder(new SolidColorBackgroundBuilder(255, 0, 0, 100))
        .groundRenderer(new RaysGroundRenderer())
        .linkToItem(true)
        .build();
```

B) Using Constructor:
```java
Rarity rarity = new Rarity(
        new SingleColorRarityNameProvider(
                Component.literal("Legendary"),
                255, 165, 0, 255
        ),
        new SolidColorBackgroundBuilder(255, 0, 0, 100),
        new NameParser(),
        new RarityTooltipProvider(),
        new RaysGroundRenderer(),
        true
);
```

After creating your Rarity, you need to register it in RarityRegistry. You need to do this on common mod initialization:
```java
RarityRegistry.register(Items.DIAMOND, rarity);
```

<details>
<summary>Additional information</summary>

Field linkToItem(true) means ground rendering effects will follow the item (rotate and move), whereas false will render those effect at ItemEntity location

</details>