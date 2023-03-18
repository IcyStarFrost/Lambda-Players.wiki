## Introduction
Here you can find sections about adding your own custom content to Lambda Players


$\textsf{\LARGE\&#9888;\kern{0.2cm}\Large Important}$ <br>
You must go into Utilities and click `Update Lambda Data` after any changes related to adding new things to the Lambda Players (names, profiles, props, sprays, etc)  for it to take effect.



***

## Profile Pictures
By default, each Lambda's profile picture is the spawnicon of their playermodel. This will show you how to add custom profile picture images to the Lambdas

Profile Pictures can be seen via the default Garry's Mod Scoreboard, Voice Chat Popups, or by whatever other way.

![image](https://user-images.githubusercontent.com/109770359/218589161-01cc8e0e-9153-4fa3-8d88-b09843b65bc5.png)


Custom Profile Pictures can be added by putting .png, .vtf, and .jpg images in either of these folders;
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\garrysmod\materials\lambdaplayers\custom_profilepictures`
<br>or
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\materials\lambdaplayers\custom_profilepictures`

> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> You can create sub folders in `custom_profilepictures` containing images to be able to organize your image files.



***

## Names
Custom names can be added in the in game Name Panel found in the Spawnmenu at Lambda Players>Panels. The panel allows you to export your names to share with others. The panel is also capable of importing nameexport.json files full of names or txt files full of names formatted like
```
Garry
Sora
Breen
```

> $\textsf{\Large\&#x26A0;\kern{0.2cm}\normalsize Warning}$ <br>
> **Due to a issue with JSON to Table conversion in GLua, you can only have a total of 15,000 names! Issues may occur if you go above that limit**


Files you want to import should go in:
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\garrysmod\data\lambdaplayers\nameimport`

<br>Preview of the name panel.

![alt text](https://cdn.discordapp.com/attachments/696733081763315803/1041036572562296954/image.png)

> $\textsf{\Large\&#x26A0;\kern{0.2cm}\normalsize Warning}$ <br>
> Remember to Update Lambda Data or newly added names wont be registered.

## Custom Voice lines
You can add custom voice lines that will be collectively used amongst every Lambda that doesn't have a Voice Profile

Custom Voice lines can be used by creating folders containing specific voices in either of these folders;
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\sound`
<br>or
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\garrysmod\sound`

You can then define which directory to use relative to the "sound" folder.

For example, if your idle voices lines are located in
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\sound\somefolder\vo\(sounds files here)`
<br>You would input `somefolder/vo` in the Idle Directory path. You can find all the Voice Type Directory Settings in Voice Options  

![image](https://user-images.githubusercontent.com/109770359/218590622-073b6413-eead-4edb-b2a7-fc8544c539ed.png)




<br>Example of taunt directory being in `DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\garrysmod\sound\lambdaplayers\vo\taunt`

![alt text](https://cdn.discordapp.com/attachments/696733081763315803/1040465456131231754/image.png)

> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> Any folders inside the directory will also be included so take advantage of this for better organization of your sound files.

See the Voice Profile section to learn about what each voice type is used for. Note that this will not include any module's voice types. You will have to refer the module's description

***

## Voice Profiles
Similar to Voice Packs for Zeta Players, Voice Profiles is a pack of voice lines that a individual Lambda can use. Think of it as a way of making specific voices instead of a massive mix of random voicelines. Unlike Custom Voice Lines, Voice Profiles will not be added to the list of Voice Lines. 

> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> Lambda Players have backwards compatibility for Zeta Voice Packs. This means you can install Zeta VPs on the workshop and be able to use them for Lambda Players

Voice Profiles can be added by creating folders in either of the following folders;
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\sound\lambdaplayers\voiceprofiles\( Names of the Voice Profiles )`
<br>or
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\garrysmod\sound\lambdaplayers\voiceprofiles\( Names of the Voice Profiles )`

Inside your Custom Voice Profile, you can add the following folders relating to a Voice Type. This includes any module's Voice Types
```
assist | Voice lines that are used when a different entity kills a Lambda's enemy
fall | Voice lines that are used when a Lambda is falling from a high height
panic | Voice lines that are used when a Lambda "panics"
idle | Voice lines that are used randomly
death | Voice lines that are used when the Lambda Player is killed
kill | Voice lines that are used when the Lambda Player kills someone
taunt | Voice lines that are used when a Lambda Player is about to attack someone
laugh | Voice lines that are used when a Lambda Player laughs at someone
witness | Voice lines that are used when a Lambda Player witnesses someone die
```

<br>Example of a Voice Profile

![image](https://user-images.githubusercontent.com/109770359/201493628-63bc45f0-492a-442c-b9f1-8217d45885c4.png)


<br>There are a few ways to make use of Voice Profiles.
* Turn up Voice Profile Chance in `Lambda Server Settings.` This will be the chance a Lambda Player will spawn with a random Voice Profile

![image](https://user-images.githubusercontent.com/109770359/201493491-ee075918-1639-4308-a742-ca11a90011b8.png)


* Manually select a Voice Profile in `Lambda Player Settings`

<br>![image](https://user-images.githubusercontent.com/109770359/201493494-82f78fee-f0c7-41df-a7a7-91b2642fbf3e.png)
* Assign a Voice Profile to a Lambda Profile







***

## Lambda Profiles
Specific Lambda Players can be made through the Profile Panel. For example, you create a Profile that will use the name Breen and have that Profile use the Breen model, have a certain personality, a certain voice, ect.

<br>To start making a profile, go to Panels and press `Open Profile Panel`

![image](https://user-images.githubusercontent.com/109770359/202868464-4a377da5-4bb5-47bb-86af-7619112439a3.png)

<br>You should see something like this

![image](https://user-images.githubusercontent.com/109770359/202868604-e7baa9eb-cd86-416c-be1b-3919396a430e.png)


Let's start with navigating the panel before doing any profile creations.<br>
<br>**First**, Put your cursor to the bottom right corner of the panel and resize if you want.<br>
<br>**Second**, the panel will have arrows on each bottom corner which will scroll left or right.
<br>![image](https://user-images.githubusercontent.com/109770359/202868705-c356e4c7-75ba-49c7-a8c7-cb96dee6c1f8.png)

<br>**Third**, each pillar of settings will have a scroll bar as well that will scroll vertically. That's pretty much it for navigating this panel. Let's begin to create a Profile. For this guide I will make a Profile named Eve.

![image](https://user-images.githubusercontent.com/109770359/202868793-48971a92-51c3-4220-8af2-378d8877b12e.png)

<br>Normally this is the name that a Lambda Player has to spawn with in order to use this profile but `Profile Use Chance` in `Lambda Server Settings` can force a Profile Lambda to spawn.

![image](https://user-images.githubusercontent.com/109770359/202868873-62d231b5-e855-4124-9ad0-1ea82198e39e.png)

<br>For Eve, I think I will select the Female Metro Cop model by simply scrolling through the list of playermodels and clicking on it.

![image](https://user-images.githubusercontent.com/109770359/202868941-e0cff2a1-bc1c-47f2-bce0-3d65f5ae6259.png)

<br>You can scroll to the far right to find the Bodygroups and Skins section. However since our model doesn't have skins nor bodygroups we will not worry about that.

![image](https://user-images.githubusercontent.com/109770359/202915587-a375426e-f880-4b0a-9de9-7da63cf61206.png)

<br>Next I need to give "her" a profile picture. If you don't know how to add Profile Pictures, please scroll up to the Profile Picture section. I'm gonna look through the Profile Pictures and find one that I want to use 

![image](https://user-images.githubusercontent.com/109770359/202869021-11d43e65-506d-440b-8d73-be49b0a72e00.png)
<br>![image](https://user-images.githubusercontent.com/109770359/202869045-8e5d2f63-94bd-47ad-859b-66abf7f0fc4b.png)

<br>In my case, I already have a Profile Picture ready for use. Since Profile Pictures are relative to the `lambdaplayers\custom_profilepictures` folder, I can input this file path.

![image](https://user-images.githubusercontent.com/109770359/202869108-e8fb73cd-004c-444c-a671-7629fdacd5b1.png)

<br>Notice that there is now a image under the text box. This means we inputted the path correctly

The rest in this pillar of settings is pretty much self explanatory

![image](https://user-images.githubusercontent.com/109770359/202869153-bbcb6614-3281-4758-9f90-d291be06c18d.png)

<br>Next, let's tweak the personality settings. These are the default personality sliders.

![image](https://user-images.githubusercontent.com/109770359/202888441-8a599cc4-6267-41e2-8587-cc22c64fc9b1.png)

<br>Eve to me isn't the type that would really fight people so I'll make her favor building and stuff over combat

![image](https://user-images.githubusercontent.com/109770359/202888434-7eb6140c-7ba6-40c8-b5ac-e6592af046c0.png)

<br>After that, let's move onto the colors. I want the colors to sorta match the colors in the Profile Picture so I'll choose them according to that. In regards of the use check boxes, turning those off make whichever color to be random

![image](https://user-images.githubusercontent.com/109770359/202888464-86ffe15a-f948-4148-bf49-69839a42170d.png)

<br>Notice the Playermodel Preview changes as you change the playermodel color

![image](https://user-images.githubusercontent.com/109770359/202869323-865b0f9e-aa1a-4388-95f9-842e155c7298.png)

<br>And that's it! That's all you really have to do to make a profile. Now what's left is to save it. To the right of the panel, you will see a List Panel and 3 buttons.

The list will show all your saved profiles which you can load by double clicking them or remove them by right clicking them. The panel will ask you if you are sure you want to delete whatever profile as added security.
At the top of the list is a search bar where you can search for specific profiles.

![image](https://user-images.githubusercontent.com/109770359/202869374-92abdf57-70e7-42ec-bb00-34ec59037dde.png)

<br>Anyway, there are two buttons we want to look at. `Save Profile` and `Save To Server`. 

**What's the difference?**
<br>In _singleplayer_, both buttons will save your profile to your computer. 
<br>In _multiplayer_, the `Save To Server` will save the Profile to the Server's files only if you are the host or are a Super Admin. This would be your files if you are the host of the multiplayer server. `Save Profile` will always save the profile to your own Profiles. 

For the last button, `Request Server Profiles` will send a request to the Server to send its Profiles to you so you can edit it. This will only work for Super Admins that are not the host because the host already *has* the Server's Profiles

<br>I will now press `Save Profile` and there it is! It is now saved

![image](https://user-images.githubusercontent.com/109770359/202869845-f0691422-129c-4a86-b15d-c05bf6ea043a.png)

> $\textsf{\Large\&#x26A0;\kern{0.2cm}\normalsize Warning}$ <br>
> Remember to Update Lambda Data or newly added profiles wont be registered.

![image](https://user-images.githubusercontent.com/109770359/202869883-cb336e9e-64e5-4c0b-8fbb-238adb896af0.png)

<br>My Profile Chance is to 100% so this means profiles will always spawn as long as they don't already exist. Here we can see Eve in game now. That's all you have to do. Happy Profile Making!

![image](https://user-images.githubusercontent.com/109770359/202869913-39279f39-fd5a-4e38-a1b5-b172ae1b88b5.png)



***

## Sprays
Sprays are images that Lambdas can place in-game like in Team Fortress 2.

_Example of a Spray on a wall_

![image](https://user-images.githubusercontent.com/109770359/218593493-0cf8f875-d02f-4623-9886-6a0a10370536.png)


<br>To add sprays, place the following image files to the directory below: .VTFs, .PNGs, and .JPGs (DON'T CONFUSE .JPG with .JPEG! .JPEG WILL NOT WORK!)
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\materials\lambdaplayers\sprays`

You have to create the folders as they are not automatically created for you and can't be. 

> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> You can add sub-folders in the `sprays` folder for better organization of your sprays.



***

## Text Chat
Text chat returns with a highly more flexible system for both users and developers.

Let's start with adding your own custom text lines.

In the Panels category, you will find the Text Panel

![image](https://user-images.githubusercontent.com/109770359/205150856-7db52151-16c2-4f09-92c2-e22414556362.png)


Press the button and you'll see something like this

![image](https://user-images.githubusercontent.com/109770359/218594140-b7b63c03-0879-4de1-8ab1-2e4c7c6a6bc3.png)

At the bottom of each Text Type you'll see a text box you can use to add text lines with. Simply just type in a line and press enter 

That's literally it.

You are able to import text lines as well when you press the import button. Just follow the instructions the import panel gives you.

[To learn more about Text Types and others, visit the Text Chat page of this wiki](https://github.com/IcyStarFrost/Lambda-Players/wiki/Text-Chat)

***

## Text Profiles
Similar to Voice Profiles except for Text Chat Lines. Text Profiles allows you to make a specific set of text lines to fit whatever goal you want. For example, making a Text Profile for someone that is usually toxic or a Text Profile for someone who is chill.

To create a Text Profile, start by creating the Text Profile folder in either of these directories;
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\materials\lambdaplayers\textprofiles`
<br>or
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\garrysmod\materials\lambdaplayers\textprofiles`

After that, create a folder with whatever name you want your Text Profile to have. For example,
<br>`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\materials\lambdaplayers\textprofiles\shane`

Lastly, put any JSON formatted or newline formatted text files into your Text Profile.

*Newline format looks like this*

![image](https://user-images.githubusercontent.com/109770359/205223109-0054b7c1-2aec-49c7-a36d-9c2f8b0bed71.png)


> $\textsf{\Large\&#x26A0;\kern{0.2cm}\normalsize Warning}$ <br>
> Your text file names must be the exact same as a existing Text Type!

If you don't know any of the default Text Types please read here https://github.com/IcyStarFrost/Lambda-Players/wiki/Text-Chat#text-types<br>
If you are adding to a Text Type added by an addon, either see if the addon documented the new Text Types or visit the Text Panel in game and it will show you the exact Text Type names like: ![image](https://user-images.githubusercontent.com/109770359/205222088-017d2f13-2c83-4706-bfa3-6f8e599f1057.png)

Examples:

`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\materials\lambdaplayers\textprofiles\shane\idle.txt`<br>
Lambdas using this Text Profile will now use whatever is in the idle text file

`DRIVE:\Program Files (x86)\Steam\steamapps\common\GarrysMod\sourceengine\materials\lambdaplayers\textprofiles\shane\deathbyplayer.txt`<br>
Lambdas using this Text Profile will now use whatever is in the deathbyplayer text file when they are killed by a player

That is all that's to Text Profiles. It's that simple!



***

$\textsf{\LARGE\&#9888;\kern{0.2cm}\Large Important}$ <br>
You must go into Utilities and click `Update Lambda Data` after any changes related to adding new things to the Lambda Players (names, profiles, props, sprays, etc)  for it to take effect.