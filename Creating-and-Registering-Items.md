In order to create a Custom Item, you must first pick the Custom Item Type that you will be using, then create the Custom Item's Class and specify its properties, and, finally, register it during the initialization period. This page will contain all the info you need to do that.

###Choosing the Custom Item Type

The Additions API contains individual classes that makes it easier to code for a specific Item Type. These are split up into two types: the plain Custom Items, which do not contain a texture, and the Textured Custom Items. All the classes that are available are the following:

Plain Custom Items | Textured Custom Items
------------ | -------------
CustomItem | CustomTexturedItem
CustomTool | CustomTexturedTool
CustomArmor | CustomTexturedArmor
CustomLeatherArmor | CustomTexturedLeatherArmor
CustomBow | CustomTexturedBow

Here's a detailed analysis of their abilities:

#### Custom Item

Using a Custom Item or Custom Textured Item, you can create simple items that do not fall into the other types of items. A good example of a Custom Textured Item is the Slime Bucket. The Slime Bucket is a Vanilla Additions Item that changes texture when you move in and out of a Slime Chunk. It is recommended that you use a Diamond Hoe as the base item if you wish to make a Custom Textured Item as it has many durability points to which textures can be assigned and doesn't have any abilities if you use `setHoeAbilities(false)`.

#### Custom Tool

Using a Custom Tool or Custom Textured Tool you can create Swords, Axes, Pickaxes, Shovels, Hoes and any other type of weapon or tool that has attributes such as Attack Speed and Attack Damage. You will have to base your item off of an already existing tool in Vanilla Minecraft, such as a Diamond Sword. This Class makes it easier to create tools, as you can easily change the Attack Speed and Attack Damage by using `addAttackSpeed(double)` and `addAttackDamage(double)` methods respectively, that will be covered in detail in the item creation stage.

#### Custom Armor

Using these classes, you can create Custom Armor pieces. You will have to base your item off of an already existing armor piece in Vanilla Minecraft, such as a Diamond Chestplate. These classes also provide easy methods to change the Armor and Armor Toughness by using the `addArmor(double)` and `addArmorToughness(double)` methods respectively. **WARNING:** You cannot change the texture of the Custom Textured Armor! The only thing you can change is the texture of the icon. In order to get around this problem, you must use Custom Leather Armor and set a different color to give the illusion of a different texture.

#### Custom Leather Armor

Using these classes, you can create Custom Armor pieces that are based off of leather armor. These classes provide easy methods to change Armor and Armor Toughness, just like Custom Armor, but also provide a method to change the color of the Leather Armor by using `setColor(color)`. **WARNING:** You cannot change the texture of the Custom Textured Armor! The only thing you can change is the texture of the icon. In order to get around this problem, you must set a different color to give the illusion of a different texture. The Additions API provides by default a resource pack that smooths out the Leather Armor Texture and will give a more realistic look to any armor that you create that has a different color. You cannot, however, hide the "*Colored*" text that Minecraft inserts into the the lore of the item. 

#### Custom Bow

Using these classes, you can create Custom Bows and then use Custom Events to detect arrows shot by the Custom Bow. You can also use the Custom Textured Bow to add a textures to all 4 states of a bow.

 