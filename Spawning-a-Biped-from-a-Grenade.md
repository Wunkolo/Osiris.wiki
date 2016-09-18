# Prerequisite 

* [Cheat Engine](http://www.cheatengine.org/)
* Having done the [Forge Tutorial Swap](https://github.com/Wunkolo/Osiris/wiki/Alternate-map-in-Forge-Offline-Tutorial) swap.

***

# How to Achieve 

#####1. Make sure you have Halo 5 forge open on the tutorial map.
#####2. Go into cheat engine and search **'73 6E 65 6C 9F 51 CF 28'** with Value type 'Array of Byte'. You should get back multiple results. As this is constantly moving it will be completely different for you as it is for me. So you will have to keep trying till you find the one that works for you.
#####3. Double click one of the values and add it to the bottom. Click it while its at the bottom and ctrl+b. The memory view will open you should see something like https://vgy.me/Jj6RWf.png.
#####4. So if you look in the middle you will see snel written twice. What you going to want to do is swap the first snel for **ejbo**(What is known as the prediction type) and the second one for **dpib**.
#####5. Once you have done that you need go to want to do is click just after the **dpib** (Something like this https://vgy.me/fdJOHa.png) you will see a value on the left side light up yellow. This is where the tag index begins. For example for me that tag index is **9F 51 CF 28**.
#####6. You want to swap this value for a biped index for example, **BB 8D D3 46** this will swap the biped spawned from the grenade to locke.

***

#####**Useful Resource**: https://github.com/Wunkolo/Osiris/wiki/Biped-List

**Note:** If you experience any issues. Don't post them to the Issues part of this git. Go to https://discord.gg/U9DsgzJ. We have experienced modders in there
who can help you.