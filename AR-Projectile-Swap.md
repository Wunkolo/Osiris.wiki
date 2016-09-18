# Prerequisite 

* [Cheat Engine](http://www.cheatengine.org/)
* Having done the [Forge Tutorial Swap](https://github.com/Wunkolo/Osiris/wiki/Alternate-map-in-Forge-Offline-Tutorial) swap.

***

# How to Achieve 

So today we are going to be swapping the AR Projectile to fire the tank shell. 

#####1. Make sure you are on glacier or any map you may have swapped to.
#####2. Go into cheat engine and to the right search in the box **'2F0EDE1E70726F6A'** making sure you have 'Hex' ticked and the value type set to **'8 Bytes'**. Hit 'First Scan'.
#####3. A value should be found to the left. Double click it so that it goes to the bottom. 
#####4. Click the value at the bottom and ctrl+b. You should now be opened into the memory view. (Like this https://vgy.me/hkelZG.png)
#####5. On the first line you will see **1E DE 0E 2F** This is what is known as the tag index this is what you will be swapping.
#####6. Now we are going to take them numbers and swap them with **'D7 54 6B 2A'** this is the tag index for the tank shell projectile. Now if you go back into game you should see that your AR is now firing scorpion tank shells.

***

#####**Useful further resource:** https://github.com/Wunkolo/Osiris/wiki/Weapon-Projectile-List

**Note:** If you experience any issues. Don't post them to the Issues part of this git. Go to https://discord.gg/U9DsgzJ. We have experienced modders in there
who can help you.
