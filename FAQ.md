# Why am I crashing with Lambdas?


There could be numerous of reasons why you are crashing. Here are the known reasons for crashes:

* You have too many addons running. Try cutting down on your addon count
* You are playing a map that's too complex and large. I.E gm_fork. Try to play in smaller and less complicated maps like gm_construct. Pathfinding is expensive
* You have Serverside ragdolls turned on in Utilities. Turn it off. 
    - **While unconfirmed, it's speculated that x86-64 branch will crash when a NPC/NextBot is killed, and if their ragdoll is Serverside. It won't crash if it's clientside ragdolls.**

***

# Will Lambdas support other gamemodes?

![cobra-kai-terry-silver](https://user-images.githubusercontent.com/109770359/223331060-a48182cc-b01d-4927-8bdc-c8c11b99f310.gif)

Reason being these are nextbots. They can't and won't ever because they simply aren't actual players.

***

# Will Lambdas support SWEPs I have installed?

Lambdas used to be able to use SWEPs but that feature was long been removed. Reason the feature was removed because it was unstable and relied on the unreliable fake isplayer feature. Nextbots are not meant to be faked as players in code. That should be reserved for actual fake client bots. I.e bots created by the console command `bot`

# Lambda Player aren't moving around, or doing anything, why?

You're most likely playing on a map that doesn't have a navmesh. Lambda Players can move around, but will not fully be 100% functional. To create a navmesh, do `nav_generate`. If you get and error with `"No walkable seed found"`, do `nav_mark_walkable`, then `nav_generate`.