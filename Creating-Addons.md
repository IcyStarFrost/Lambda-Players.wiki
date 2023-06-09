## Introduction
Here you will learn how to upload your custom content to the Garry's Mod Workshop. This page assumes you know what each custom content is and how they are used. If you don't know what a certain thing is, please visit the [Adding Custom Content](https://github.com/IcyStarFrost/Lambda-Players/wiki/Adding-Custom-Content) page.


> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> When you are creating addons for Lambda Players, it is prefered you add [LambdaPlayers] as the first thing in your addon name just so it's easy to search for addons that add stuff to Lambda Players.

## Adding content

### Profile Pictures
Addons that add profile pictures should have the following file path:
<br>`ADDONNAME/materials/lambdaplayers/custom_profilepictures/( Any .png/.jpg/.vtf image files)`


***

### Names

Text files or JSONs must have their file extensions renamed to .vmt in order for them to be able to be uploaded to the workshop!

Addons that add custom names should have the following file path:
<br>`ADDONNAME/materials/lambdaplayers/data/customnames/( Name .VMT files here )`



***

### Custom Voice lines
Addons that add voice lines should have the following file path:
<br>`ADDONNAME/sound/lambdaplayers/vo/custom/(possible folders are: death, taunt, idle, kill, laugh, assist, witness, panic, fall)/( Any sound files here.)`

> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> It is preferable to use MP3 format instead of WAV format for storage and size reasons. WAV takes more size than .MP3 does. 

$\textsf{\LARGE\&#9888;\kern{0.2cm}\Large Important}$ <br>
Make sure that the sound files have a unique name, so they won't override any other sounds that may have the same name.



***

### Voice Profiles
Addons that add Voice Profiles should have the following file path:
<br>`ADDONNAME/sound/lambdaplayers/voiceprofiles/( Voice Profiles )`

<br>Example of a Voice Profile

![image](https://user-images.githubusercontent.com/82725572/216131430-4efbef82-3247-4df5-96f2-1666e5afce05.png)


***

### Sprays
Addons that add sprays should have the following file path: 
<br>`ADDONNAME/materials/lambdaplayers/sprays/(Any .VTF, .PNG, .JPG image files here)`

***

### Text Chat Lines
Addons that add new texttypes should have this filepath:
<br>`ADDONNAME/materials/lambdaplayers/data/texttypes/( JSON formatted or newline formatted text lines .VMT files go here )`

Addons that add **onto** existing texttypes should have this filepath:
<br>`ADDONNAME/materials/lambdaplayers/texttypes/( JSON formatted or newline formatted text lines .VMT files go here )`

$\textsf{\LARGE\&#9888;\kern{0.2cm}\Large Important}$ <br>
If you placed the text files in the filepath that adds onto another text type, you must have your files be renamed like `{Text Type}_{Unique Name}` For example, `idle_mycustomidlelines`. Since I put idle to the left of the underscore, those text lines will be added onto the existing lines in the idle text type. This is so you can prevent conflicts with other addons

The reason why it's specific is so that they obey properly to either one of these

![image](https://user-images.githubusercontent.com/109770359/206083452-53e9a7bf-8091-4726-92a7-726473905e75.png)

***

### Weapons
Addons that add new weapons should have the following file path: 
<br>`ADDONNAME/lua/lambdaplayers/lambda/weapons/( Any weapon .lua file )`

[Learn how to create weapons here](https://github.com/IcyStarFrost/Lambda-Players/wiki/Coding-Side)


## Uploading Addon
### Using gmpublisher
When you open up gmpublisher you should get a screen with all your previously uploaded addon and a **[publish new]** button
<br>![ss (2022-12-05 at 12 00 09)](https://user-images.githubusercontent.com/9823203/205639465-a1642025-7df8-4852-a595-ffbc77559c04.png)
<br>You'll need to press that button and it will bring up the addon creation menu.

#### Addon creation menu
Here I will be explaining all the important information of the left panel. 
The middle panel shows you what is exactly going to be sent.
You usually don't have to touch the right panel if you limited yourself to the above types of files.

![explanationmenu](https://user-images.githubusercontent.com/9823203/205642767-f1a6bc1e-8d72-4014-a815-87fc92a3a793.png)
<br>$\textsf{\normalsize 1.}$ The image of your addon. It changes whenever you import a new one.
<br>$\textsf{\normalsize 2.}$ The button to import an image. It is limited by types and size.
<br>$\textsf{\normalsize 3.}$ The path to your addon.
<br>$\textsf{\normalsize 4.}$ The name of your addon. This should start with `[LambdaPlayers]`
<br>$\textsf{\normalsize 5.}$ The type of your addon. This should be `Server Content`
<br>$\textsf{\normalsize 6.}$ The tags of your addon. This can be whatever you feel like fits.
<br>$\textsf{\normalsize 7.}$ The button to publish your addon. It is greyed out until everything is correct.

#### Exemple of creating addon
I'm going to upload a weapon pack that I made for the Lambda Players.<br>
You would want to begin by locating the addon folder using the button next to the "Addon path".
<br>![ss (2022-12-05 at 12 01 00)](https://user-images.githubusercontent.com/9823203/205644070-bee50a79-581d-492c-84f4-75e1a528c847.png)

You would go to my addon folder and press the Select Folder button in the explorer.
<br>![ss (2022-12-05 at 02 02 25)](https://user-images.githubusercontent.com/9823203/205644268-73b4aedd-26c0-4607-974c-79e442fcb818.png)
![ss (2022-12-05 at 02 05 31)](https://user-images.githubusercontent.com/9823203/205644420-2aafce1e-fdcf-40d2-aae0-049828b944b9.png)

After doing that, the middle panel will show you what is inside that addon. For me I only have a lua folder containing the weapons for the Lambda Players.
<br>![ss (2022-12-05 at 02 07 00)](https://user-images.githubusercontent.com/9823203/205644668-083a24f4-4780-4ab0-b2e6-ab92dd0c2b22.png)

Now you'll want to give your addon an image that fits your addon one way or another to avoid using the default picture shown. Click on the Browse button and look for a picture using the explorer.
<br>![ss (2022-12-05 at 12 00 57)](https://user-images.githubusercontent.com/9823203/205645018-02fddd58-010c-4ae8-a254-084bfe3e9fa2.png)

After finding a picture and opening it, the preview picture will update provided that it is the correct format and size.
<br>![ss (2022-12-05 at 12 02 17)](https://user-images.githubusercontent.com/9823203/205645322-00025ec3-bd3d-4c8c-81fa-e35c43dc1792.png)

Now you'll want to give it a name. Since we are uploading a weapon pack for the Lambda Players, we **_should_** write `[LambdaPlayers]` before anything else. It is just to make sure that it is easily distinguishable by other users.<br>
<br>![ss (2022-12-05 at 12 02 30)](https://user-images.githubusercontent.com/9823203/205645872-85fba494-1e02-4374-8371-91889d69b10b.png)<br>
Here I have decided to name my addon `[LambdaPlayers] Weapon Pack - Counter-Strike: Source`

The remaining touch is the addon type and tags.<br>
We suggest using `Server Content` for the type since it is content for the Lambda Players.<br>
As for the tags, use whichever tags you think fits the most. Here I selected `fun`.
<br>![ss (2022-12-05 at 12 02 38)](https://user-images.githubusercontent.com/9823203/205646449-6b9451c0-f672-44f7-886a-41c000d61221.png)

After all of this is done, you should see the Publish button being no longer greyed out. If not, check if you missed something or got an error.
<br>![ss (2022-12-05 at 12 02 42)](https://user-images.githubusercontent.com/9823203/205646721-4dd979c2-9982-4fd0-807f-d7adf04d1956.png)

All that's remaining is to press that button and wait for it to upload.<br>
After that it will show up in the "My Workshop" tab and automatically load the steam workshop page in your browser.
<br>![ss (2022-12-05 at 02 20 02)](https://user-images.githubusercontent.com/9823203/205647133-81347f80-b340-4c01-91cc-4298c5966e5e.png)

The final step is giving your newly uploaded content a description, extra images if you have any and to make it public if you want to. All of this is possible directly on the workshop page of your addon since you are the creator.
<br>![ss (2022-12-05 at 02 22 38)](https://user-images.githubusercontent.com/9823203/205647608-8944e27c-b389-4b5c-92ae-bb2c4d470542.png)

> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> It is recommended to put the Lambda Players workshop addon as a required item for your addon.
