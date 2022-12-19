## Introduction

Here you will find every hook you can use with `hook.Add()` to extend upon any of Lambda's Features

## Hooks

***
### `LambdaOnConvarsCreated`
$\color{white}\textsf{\normalsize Must be Shared!}$

This hook allows you to create convars using Lambda's  `CreateLambdaConvar()` and `CreateLambdaColorConvar()` function.

```
CreateLambdaConvar( name, val, shouldsave, isclient, userinfo, desc, min, max, settingstbl )

name | String | The name of the Convar
val | String | The default value of the Convar
shouldsave | Bool | If the Convar should save
isclient | Bool | If the Convar should be client-side
userinfo | Bool | If the server can access the client-side Convar
desc | String | The description of the Convar
min | Number | The minimum number the Convar can go
max | Number | The maximum number the Convar can go
settingstbl | Table | The table to build settings with

CreateLambdaColorConvar( name, defaultcolor, isclient, userinfo, desc, settingstbl )

defaultcolor | Color | The default Color

-- Possible settingstbl variables --

type | String | Must be one of the following: Slider, Bool, Text, Combo. For Colors, you must use CreateLambdaColorConvar()
name | String | Pretty name
decimals | Number | Slider only! How much decimals the slider should have
category | String | The Lambda Settings category to place the convar into. Will create one if one doesn't exist already
options | Table | Combo only! A table with its keys being the text and values being the data

```

See lambdaplayers/autorun_includes/shared/convars.lua


***
### `LambdaOnConCommandsCreated`
$\color{white}\textsf{\normalsize Must be Shared!}$

This hooks allows you to create Console Commands using `CreateLambdaConsoleCommand()`

```
CreateLambdaConsoleCommand( name, func, isclient, helptext, settingstbl )

helptext is the same as desc above

This is pretty self explanatory

```

See lambdaplayers/autorun_includes/shared/d_consolecommands.lua


***
### `LambdaOnProfilePanelLoaded`
$\color{orange}\textsf{\normalsize Client-Side / Shared}$

This hook allows you to add onto the Profile Panel that will handle any variables you want using `LambdaCreateProfileSetting()`

```
LambdaCreateProfileSetting( panelclass, variablename, category, callback )

panelclass | String | The class name of the panel to add to the Profile Panel.

Currently the only supported classes 

DTextEntry
DCheckBox
DNumSlider
DColorMixer
DComboBox

variablename  | String |  The variable name that will be applied to the Lambda. For example, inputting "testvar" will add a variable on the Lambda with the name testvar which can accessed by .testvar on the Lambda Entity
category  | String |  The panel category to put your setting in. You can place settings in the same category and they will be added onto each other
callback( createdpanel, parentpanel )  | Function |  The function that will be called when the panel is created

```

See lambdaplayers/autorun_includes/shared/z_z_lambda_profilepanelextras.lua


***
### `LambdaCanTarget( Entity Lambda, Entity Target )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Player wants to know if they can attack someone. Return true to make them not attack the target


***
### `LambdaOnLoadPickupFuncs`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*Pickup functions are the functions called when a Lambda Player wants to "pickup" a entity. For example, healing with a medkit and gaining armor by armor battery*

This hook can be used to add custom functions to handling "picking up" entities with `LambdaPlayers_AddItemPickup()`

```
LambdaPlayers_AddItemPickup( class, func )

class | String | The entity class name to register the pickup function for
func( Entity lambda, Entity pickedupent ) | Function | The function to be called when a Lambda Player picks up the provided entity class. 

```

See lambdaplayers/autorun_includes/server/globals.lua


***
### `LambdaOnVoiceTypesRegistered`
$\color{white}\textsf{\normalsize Must be Shared!}$

This hook can be used to add custom Voice Types ( Like the defaults of, Idle, Death, Kill, ect ) with `LambdaRegisterVoiceType()`

```
LambdaRegisterVoiceType( voicetypename, defaultpath, voicetypedescription )

voicetypename    | String |  The name of the voice type. Should be lowercase letters only
defaultpath  | String |  The default directory for this voice type
voicetypedescription     | String |  The description of when this voice type is typically used
```

See lambdaplayers/autorun_includes/shared/d_registervoicetypes.lua



***
### `LambdaOnRegisterSWEPS`
$\color{white}\textsf{\normalsize Must be Shared!}$

This hook can be used to register a SWEP or Base to allow the Lambdas to use with `LambdaRegisterSWEP()`

```
LambdaRegisterSWEP( classorbase, origin, islethal, handlefunction )

classorbase      | String |      The weapon class name or base name to register. Registering a base will include every weapon that derives from the base
origin           | String |          Where the weapons come from
islethal         | String |          if the weapon is lethal
handlefunction   | Function |        The function used to setup Combat data for Lambda
```

See lambdaplayers/autorun_includes/shared/lambda_swepsupporting.lua


***
### `LambdaOnProfileApplied( Entity lambda, Table profileinfo )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Profile is applied onto a Lambda Player. 

See function `:ExportLambdaInfo()` for profileinfo table structure



***
### `LambdaPlayerSay( Entity lambda, String text, Bool teamOnly )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Players sends a message in Text Chat. Return "" to block the message or return a non empty string to replace the text



***
### `LambdaAddKeyWords`
$\color{#03a9f4}\textsf{\normalsize Server-Side / Shared}$

This hook can be used to add Key Words to list of key words with `LambdaAddTextChatKeyWord()` and `LambdaAddConditionalKeyWord()`

```
LambdaAddTextChatKeyWord( keyword, replacefunction )

Key words are typically incased with / for example, /self/
keyword      | String |      The word that will be detected and replaced
replacefunction( lambda )      | Function |      Return a string in the function to replace the keyword with


Conditional Key words are typically incased with | for example, |highping|
-- keyword      | String |      The word that will be detected and will test the conditionfunc if the text line the keyword originated from can be used
-- conditionfunc( lambda )      | Function |      Return true to allow the text line to be used
LambdaAddConditionalKeyWord( keyword, conditionfunc )

```

See lambdaplayers/autorun_includes/shared/lambda_textchatkeywords.lua



***
### `LambdaGetDisplayColor( Entity lambda, Player ply )`
$\color{white}\textsf{\normalsize Must be Shared!}$

*ply is the Player we are getting the Color for*

Called when the addon wants to get the Display Color for a specific Lambda Player. Return a `Color()` to be used as a override


***
### `LambdaOnRealPlayerEndVoice( Player ply )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Real Player stops talking in voice chat



***
### `LambdaOnDataUpdate`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when Lambda's data has been updated via console command


***
### `LambdaOnToolUse( Entity lambda, String toolname )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda is about to use a tool gun tool. Return true to block the tool from being used



***
### `LambdaOnUseBuildFunction( Entity lambda, String buildfuncname )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda is about to use a building function such as spawning a prop. Return true to block the function from being used


## Lambda Player Addon Hooks

*The hooks below can be used to add onto certain features of the lambdas*
LambdaOnAttackTarget

***
### `LambdaOnUAloaded`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*Universal Actions or UActions are functions that randomly get called during a Lambda's life. Example of a UAction being weapon switching.*

This hook can be used to add a UAction function for Lambda using `AddUActionToLambdaUA()`

```
AddUActionToLambdaUA( func( Entity lambda ) )
```

See lambdaplayers/lambda/sv_x_universalactions.lua


***
### `LambdaOnToolsLoaded`
$\color{white}\textsf{\normalsize Must be Shared!}$

This hook can be used to add custom tools for Lambda to use with `AddToolFunctionToLambdaTools()`

```
AddToolFunctionToLambdaTools( toolname, func )

toolname | String | The name of the tool
func( Entity lambda, Entity target )

lambda | The Lambda Player using the tool 
target | The entity the Lambda Player wants to use the tool on
```

See lambdaplayers/autorun_includes/shared/lambda_toolguntools.lua


***
### `LambdaOnEntLimitsCreated`
$\color{white}\textsf{\normalsize Must be Shared!}$

*Entity limits can help limit a certain type of entity or range of entities. This should be used in conjunction with Tool gun tools that spawn entities or Build functions that spawn untracked entities*

This hook can be used to easily create entity limits for Lambda using `CreateLambdaEntLimit()`

```
CreateLambdaEntLimit( name, default, max )

name | String | The name of the limit
default | Number | The default limit
max | Number | The maximum value the limit can be set to
```

See lambdaplayers/autorun_includes/shared/lambda_entitylimits AND lambdaplayers/lambda/sv_entitylimits.lua


***
### `LambdaOnBuildFunctionsLoaded`
$\color{white}\textsf{\normalsize Must be Shared!}$

*Build functions are functions that are called when a lambda player wants to build/spawn something. For example, prop spawning is used by this*

This hook can be used to add custom build functions to Lambda's building using `AddBuildFunctionToLambdaBuildingFunctions()`

```
AddBuildFunctionToLambdaBuildingFunctions( spawnname, settingname, desc, func )

spawnname | String | The name of this building function. Should be lowercase
settingname | String | The name the allow setting should have
desc | String | The description of this function
func( Entity lambda ) | Function | The function that will be called
```

See lambdaplayers/autorun_includes/shared/lambda_x_buildingfunctions.lua


***
### `LambdaOnPersonalitiesLoaded`
$\color{white}\textsf{\normalsize Must be Shared!}$

*"Personalities" are functions that have chances ordered from highest to lowest applied to them. When a Lambda Player is in the idle state, each chance will be tested and if it succeeds, the function will run. Personalities are responsible for the decisions on building stuff or fighting*

This hook can be used to add custom Personalities to Lambda using `LambdaCreatePersonalityType()`

```
LambdaCreatePersonalityType( personalityname, func )

personalityname | String | The name of the personality
func( Entity lambda ) | Function | The function called when the chance for this personality passes
```

See lambdaplayers/autorun_includes/shared/lambda_personalityfuncs.lua


***
### `LambdaOnKilled( Entity lambda, CTakeDamageInfo info  )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Player is killed. This hook can be used to add onto the ENT:OnKilled() hook each Lambda Player has


***
### `LambdaOnInjured( Entity lambda, CTakeDamageInfo info )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Player takes damage. Return true to completely block damage.


***
### `LambdaOnOtherKilled( Entity lambda, Entity victim, CTakeDamageInfo info )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when someone that is not the Lambda Player dies. This hook can be used to add onto the ENT:OnOtherKilled() hook each Lambda Player has



***
### `LambdaOnOtherInjured( Entity lambda, Entity victim, CTakeDamageInfo info, Bool tookdamage )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when someone that is not the Lambda Player takes damage.



***
### `LambdaOnThink( Entity lambda, Entity lambdaWeaponEntity )`
$\color{#03a9f4}\textsf{\normalsize Server-Side\color{white} and \color{#dea909}Client-Side}$

Called when a Lambda's ENT:Think() hook runs. This hook can be used to add onto the ENT:Think() hook each Lambda Player has


***
### `LambdaOnInitialize( Entity lambda, Entity lambdaWeaponEntity )`
$\color{#03a9f4}\textsf{\normalsize Server-Side\color{white} and \color{#dea909}Client-Side}$

Called when a Lambda Player initializes. This hook can be used to add onto the ENT:Initialize() hook each Lambda Player has



***
### `LambdaAIInitialize( Entity lambda )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*This is called by the `ENT:RunBehaviour()` hook*

Called when a Lambda Player's AI Initializes and begins to run their states. Called after `LambdaOnInitialize`



***
### `LambdaOnStuck( Entity lambda, Number stucktimes )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*stucktimes is a variable that holds how many times the Lambda Player got stuck within the last 10 seconds + now*

Called when a Lambda Player gets stuck. This hook can be used to make a custom unstuck function. Return "stop" to make the Lambda Player give up in their path or return "continue" to make the Lambda Player continue down their path


***
### `LambdaOnNoclip( Entity lambda, Bool DesiredState )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Player wants to change their NoClip state. If DesiredState = true, the Lambda Player wants to noclip. If false, the Lambda Player wants to exit noclip. Return true to completely block the event


***
### `LambdaOnRemove( Entity lambda )`
$\color{#03a9f4}\textsf{\normalsize Server-Side\color{white} and \color{#dea909}Client-Side}$

Called when a Lambda Player is removed from the game.



***
### `LambdaCanSwitchWeapon( Entity lambda, String weaponclass, Table weapondata )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Player wants to switch to a certain weapon. Return true to prevent them from switching to the provided weaponclass. 
> $\color{#58A6FF}\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> This is only called by `:SwitchToRandomWeapon()` and `:SwitchToLethalWeapon()`


***
### `LambdaOnBeginMove( Entity lambda, Vector goalposition, Bool isonnavmesh )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Player starts moving to a position



***
### `LambdaOnLandOnGround( Entity lambda, Entity ent )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*ent is the entity we landed on*

Called when a Lambda Player lands on the ground


***
### `OnLeaveGround( Entity lambda, Entity ent )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*ent is the entity the Lambda "jumped" from*

Called when a Lambda Player leaves the ground



***
### `LambdaPreRecreated( Entity lambda )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called before a Lambda Player is gonna be removed and recreated. Return true to prevent a copy of the lambda from spawning. Called before `LambdaPostRecreated`


***
### `LambdaPostRecreated( Entity newlambda )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called after a Lambda Player is recreated. Called after `LambdaPreRecreated`


***
### `LambdaFootStep( Entity lambda, Vector steppos, Number mattype )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*for mattype, see https://wiki.facepunch.com/gmod/Enums/MAT*

Called before a Lambda Player plays their footstep sound. Return true to block the default footstep sounds


***
### `LambdaOnRespawn( Entity lambda )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda player respawns



***
### `LambdaOnPickupEnt( Entity lambda, Entity pickupent )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda picks up a entity such as picking up a medkit and healing or picking up a armor battery and gaining armor


***
### `LambdaOnSwitchWeapon( Entity lambda, Entity wepent, Table weapondata )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda switches to a new weapon

> $\color{#58A6FF}\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> This isn't called when Lambdas switch to SWEPs. Use LambdaOnSwitchWeaponSWEP hook for that


***
### `LambdaOnSwitchWeaponSWEP( Entity lambda, Entity swep )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda switches to a new SWEP


***
### `LambdaOnAttackTarget( Entity lambda, Entity target)`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda begins to attack someone
