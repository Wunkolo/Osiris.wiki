# Prerequisite 

* [Cheat Engine](http://www.cheatengine.org/)
* Have your FPS ingame set to 60.

***

# How to Achieve 

Add these 3 8-byte addresses to Cheat Engine.

`halo5forge.exe+34B8C50`
`halo5forge.exe+34B8C60`
`halo5forge.exe+34B8C70` 

Change them all to 8333. The reason you're changing this to 8333 because the game divides the FPS you want by 1000000 (i.e. 1000000/120 = 8333.33333_) to get the value you are poking.

***

### Credits to Xbox7887 for finding this address.

**Note:** If you experience any issues. Don't post them to the Issues part of this git. Go to https://discord.gg/U9DsgzJ. We have experienced modders in there
who can help you.