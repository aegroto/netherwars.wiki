# Introduction

Some weapons and armors can be upgraded. Those are identified by their description, which includes their current stats. For instance, if you equip a Nether Warrior Sword the tooltip will look like this:

![image](https://github.com/aegroto/netherwars/assets/11978802/0880ad7d-b139-4f4a-b154-40810ea7dbd7)

The values that define the level of an item are the following:

**Damage Level**: Increase the damage dealt
**Armor Level**: Increase the armor level, applied only when equipped in the right armor slot
**Update factor**: Efficiency of the next upgrade applied to the item. Decreases after each upgrade.

# Upgrade items
You need a Nether Anvil to upgrade the items. This node works similarly as the classical anvil, but instead of repairing items it lets you upgrade it. You can place an item by right-clicking on the Nether Anvil while wielding it.

You can find the full list of upgrade statistics in [updates.lua](https://github.com/aegroto/netherwars/blob/master/mods/netherwars_core/updates.lua)

You can also transfer part of the power from one item to another. The wielded item used to upgrade the one in the anvil will be destroyed.

# Upgrade system example
In this example we will update a Nether Warrior Chestplate beginning with these stats:

![image](https://github.com/aegroto/netherwars/assets/11978802/987d4ee5-d9be-47a9-b8af-ee0b608a485e)

Let's place the item by right-clicking on the Nether Anvil while wielding it:

![image](https://github.com/aegroto/netherwars/assets/11978802/7c7d5720-65fc-47e9-b7f3-18d9d626e501)

To upgrade the placed item, punch the anvil while wielding an item which increases the statistics of an equipment. In this instance, we will use mithril dust:

![screenshot_20230610_110129](https://github.com/aegroto/netherwars/assets/11978802/8307637d-f7a8-4073-9d38-55f56a8c0be5)

On each upgrade you will receive a message in chat describing the change in the various values of the item. In the end, the item will have the following levels:

![image](https://github.com/aegroto/netherwars/assets/11978802/29f052f1-61c6-45ae-bef3-e722312cba30)

As you can see the update factor has decreased, therefore each further upgrade will be less effective. 


