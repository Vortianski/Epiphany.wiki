# Registering a Hidden Block or Item
If you are developing a mod that integrates with Epiphany, you can register cloaked blocks and items using [DataPacks](https://github.com/Vortianski/Epiphany/wiki/DataPacks-%7C-Hidden-Items) or the Epiphany API. When using the API, you have access to additional configuration options for your blocks and items. Registering an epiphany does not require modifying your block or item classes.

## Registering Block Epiphany
Block epiphanies must be registered during your mod's initialization. This can be done in your main mod class or in a dedicated registry class.
```java
public class YourModEpiphanies {
   public void registerBlocks() {
       BlockCloakRegistry.registerBlockCloak(
          YourModBlocks.YOUR_BLOCK.get(),
          new CloakProvider (
             (entity) -> true
          ),
          BlockCloak.builder(Blocks.STONE)
             .indestructible(true)
             .model(BlockCloak.State.DISGUISE)
             .name(BlockCloak.State.MASK)
             .sound(BlockCloak.State.DISGUISE)
             .loot(BlockCloak.State.MASK)
             .permittedLoot(List.of(Blocks.STONE, Blocks.DEEPSLATE))
             .build();
       );
   }
}
```
<details>
<summary>Field explanation</summary>

`Block` - first parameter is the block that you want to register as hidden <br>
`CloakProvider` - this is a function provider. This function will be executed every time you look at block model, name etc. Don't make it overcomplicated as to not overload the game <br>
`BlockCloak` - this is a data provider for your cloak <br>
`BlockCloak.builder(cloakBlock)` - this parameter accepts block which will be used for cloaking <br>
`BlockCloak.indestructible` - is block indestructible until conditions are met <br>
`BlockCloak.model` - Parameters: 
> NONE - means original model will be used; <br>
> MASK - means model will be shuffled by using block registry (random model for parameters); <br>
> DISGUISE - means the model of cloakBlock will be used;  <br>

`BlockCloak.name` - Parameters: <br>
> NONE - means original block name will be used; <br>
> MASK - means block name will be passed with obfuscation; <br> 
> DISGUISE - means block name will be passed from cloakBlock; <br>
 
`BlockCloak.sound` - Parameters: <br>
> NONE - means original block sounds will be used; <br>
> MASK - means random block sound will be used; <br>
> DISGUISE - means block sound of cloakBlock will be used; <br>

`BlockCloak.loot` - Parameters: <br>
> NONE - means original block drops will be used; <br>
> MASK - means block drops from list of permittedLoot will be used; <br>
> DISGUISE - means block drops from cloakBlock will be used; <br>

`BlockCloak.permittedLoot` - This is a list of blocks used if BlockCloak.loot is set to MASK <br>

</details>

## Registering Item Epiphany
Item epiphanies must be registered during your mod's initialization. This can be done in your main mod class or in a dedicated registry class.
```java
public class YourModEpiphanies {
    public static void registerItems() {
        ItemCloakRegistry.registerItemCloak(
            Items.DIAMOND_SWORD,
            new CloakProvider (
               (entity) -> true
            ),
            ItemCloak.builder(Items.DIAMOND_SWORD)
                .model(ItemCloak.State.DISGUISE)
                .name(ItemCloak.State.MASK)
                .registryName(ItemCloak.State.MASK)
                .functions(ItemCloak.State.DISGUISE)
                .build()
        );
    }
}
```

<details>
<summary>Field explanation</summary>

`Item` - first field is item that you want to register <br>
`CloakProvider` - this is a function provider. This function will be executed every time you look at block model, name etc. Don't make it overcomplicated as to not overload the game <br>
'ItemCloak` - this is a data provider for your cloak <br>
'ItemCloak.builder(cloakItem)` - this parameter accepts item which will be used for cloaking <br>
'ItemCloak.model' - Parameters: <br> 
> NONE - means original item model will be used; <br>
> MASK - means random item model from registry will be used; <br>
> DISGUISE - means item model of cloakItem will be used; <br> 

`ItemCloak.name` - Parameters: <br>
> NONE - means original item name will be used; <br> 
> MASK - means original item name will be used but passed with obfuscation; <br>
> DISGUISE - means item name of cloakItem will be used; <br>

`ItemCloak.registryName` - Parameters: <br>
> NONE - means original item registry name will be used in tooltip; <br>
> MASK - means original item registry name will be used in tooltip but passed with obfuscation; <br>
> DISGUISE - means item registry name of cloakItem will be used; <br>

`ItemCloak.functions` - Parameters: <br>
> NONE - means original item functions will be used; <br>
> MASK - means item functions will be fully disabled; <br>
> DISGUISE - means item functions will be used from cloakItem; <br>

</details>