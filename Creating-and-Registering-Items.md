In order to create a Custom Item, you must first pick the Custom Item Type that you will be using, then create the Custom Item's Class and specify its properties, and, finally, register it during the initialization period. This page will contain all the info you need to do that.<br><br>

### Choosing the Custom Item Type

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

Using these classes, you can create Custom Bows and then use Custom Events to detect arrows shot by the Custom Bow. You can also use the Custom Textured Bow to add a textures to all 4 states of a bow. <br>

<br><br>

Once you have chosen your Custom Item Type, you are ready to move on to creating the Custom Item itself.<br><br>

### Creating a Plain Custom Item

Custom Items can be created any way you want, either in line by using `CustomItem cItem = new CustomItem()`  or by creating their own classes and extending CustomItem. I recommend the latter, as it allows you to check the instance of the Custom Item when using events and easily detect if a Custom Item is of a certain type.<br><br>

First off, create your Custom Item Class. In this example, I'll call it the Tutorial Item. I'll make a package named `items` and create the `TutorialItem.java` class file inside of that package. Once the class is ready, add `extends CustomItem` to inherit all the Custom Item properties. Eclipse will inform you that there is an error, so add the constructor that Eclipse requires. It should end up looking like this:

```java
public class TutorialItem extends CustomItem {

	public TutorialItem(Material material, int amount, short durability, String idName) {
		super(material, amount, durability, idName);
		// TODO Auto-generated constructor stub
	}

}
```

Since we will be specifying all of the Custom Item's properties in this class, go ahead and remove the Constructor's arguments.  It should look like this:

```java
public TutorialItem() {
	super(material, amount, durability, idName);
}
```

Now, you must specify the initial properties of the Custom Item. You will need to specify:

- **material**: The Material upon which the Custom Item will be based. Keep in mind that the Custom Item will be inheriting the Material's abilities.

- **amount**: The amount of items in the Item Stack when given in game. The Additions API is currently untested for any value other than 1, so please use 1 as your amount.

- **durability**: How many durability points will be taken off the Material.

- **idName**: The Unique ID that lets the API know which item is which. This must be similar to `plugin_name:item_name`, just like Vanilla Minecraft uses `minecraft:item_name` for its items. It is recommended that all items from your plugin use the same `plugin_name`.<br>
<br>
In my case, I will be using `Material.WATCH` for the material, `1` for the amount, `(short) 0` for the durability and `tutorial_additions:tutorial_item` for the idName. In the end, it should look like this:
```java
public TutorialItem() {
	super(Material.WATCH, 1, (short) 0, "tutorial_additions:tutorial_item");
}
```

At this point, you are free to do whatever you want with the item! There are many methods that you can use to change all kinds of properties of the Custom Item. For a full list and description of them, click [here](https://chrismin13.github.io/AdditionsAPI/com/chrismin13/additionsapi/items/CustomItem.html) to go to visit the JavaDoc. I will be changing the name, the lore and I'll be adding a Fortune 3 enchantment, but you can do whatever you want! Here's how my code ended up looking like:

```java
public TutorialItem() {
	super(Material.WATCH, 1, (short) 0, "tutorial_additions:tutorial_item");
	
	// Sets the Custom Item's name - it won't be in italic, it'll be plain white!
	setDisplayName("Timeman's Watch");
	// The CustomItem's lore - it has two lines and will be displayed in grey.
	setLore(Arrays.asList("This is an old watch", "made by Timeman's friend."));
	// This is a Fortune 3 Enchantment.
	addEnchantment(Enchantment.LOOT_BONUS_BLOCKS, 3);
}
```

Your Custom Item is ready! You might be interested in also adding a Recipe so that your players can craft the item. If so, choose the Custom Recipes tutorial on the right to check out how you can add Shaped Crafting Recipes, Shapeless Crafting Recipes and Furnace Recipes. <br><br>

While your Custom Item is ready, the Additions API still doesn't know that it should load it. In order to tell it to do so, skip to the "Initializing the Custom Items" section below!