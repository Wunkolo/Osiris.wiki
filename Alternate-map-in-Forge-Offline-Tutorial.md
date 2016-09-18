# Prerequisite 

* [Cheat Engine](http://www.cheatengine.org/)

***

# How to Achieve 

#####1) Fire up Halo 5 Forge and load up to the tutorials screen.
#####2) Open cheat engine and open the halo5forge.exe process.
![](https://vgy.me/o5bJR0.png)
#####3) Click 'add address manually' bottom right.
![](https://vgy.me/DWjbCC.png)
#####4) Add halo5forge.exe+3A25DA0 in the box and change it to type text and change the length to 50.
![](https://vgy.me/BcU25e.png)
#####5) Double click the value bit in the address at the bottom.
![](https://vgy.me/WMjgoo.png)
#####6) Change it to levels\multi\fo02_glacier\fo02_glacier
![](https://vgy.me/iTgwav.png)
#####7) Tick the box on the far left.  Go back ingame and start the tutorial.
![](https://vgy.me/SwhXXf.png)
#####8) Congratulations you have launched Forge offline mode with a different map.

***
**NOTE**: If for some reason the above doesn't work. Here are some alternate steps.

#####1. Follow the above tutorial till step 4.
#####2. Click the value at the bottom and ctrl+b. In the first line in the memory view you should see a line beginning with **6C**. Copy the value below : 

**6C 65 76 65 6C 73 5C 6D 75 6C 74 69 5C 66 6F 30 32 5F 67 6C 61 63 69 65 72 5C 66 6F 30 32 5F 67 6C 61 63 69 65 72 00 74 75 74 6F 72 69 61 6C 00 46 6F 72 67 65 2F 46 6F 72 67 65 00 00 00 00 00** 

Then click the 6 in the memory view and Ctrl+V the above into here.

#####3. Then continue with step 7.

***

##Credits to ihatecompvir for finding this address.

**Note:** If you experience any issues. Don't post them to the Issues part of this git. Go to https://discord.gg/U9DsgzJ. We have experienced modders in there
who can help you.