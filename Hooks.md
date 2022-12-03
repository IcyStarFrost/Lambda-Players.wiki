# Introduction

Here you will find every hook you can use with `hook.Add()` to extend upon any of Lambda's Features

# Hooks

***
### `LambdaOnConvarsCreated`
$\color{white}\textsf{\normalsize Must be Shared!}$

Called when all default convars have been created. Use this hook if you want use the `CreateLambdaConvar()` function to create custom convars for Lambda Players externally. 

See lambdaplayers/autorun_includes/shared/convars.lua


***
### `LambdaOnConCommandsCreated`
$\color{white}\textsf{\normalsize Must be Shared!}$

Called when all default console commands have been created. Use this hook if you want use the `CreateLambdaConsoleCommand()` function to create custom console commands for Lambda Players externally

See lambdaplayers/autorun_includes/shared/d_consolecommands.lua


***
### `LambdaOnProfilePanelLoaded`
$\color{orange}\textsf{\normalsize Client-Side / Shared}$

Called when the Profile Panel has been loaded. Use this hook if you want to add more settings to the Profile Panel using `LambdaCreateProfileSetting()` 

See lambdaplayers/autorun_includes/shared/z_z_lambda_profilepanelextras.lua


***
### `LambdaCanTarget( Entity Lambda, Entity Target )`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

Called when a Lambda Player wants to know if they can attack someone. Return true to make them not attack the target


***
### `LambdaOnLoadPickupFuncs`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*Pickup functions are the functions called when a Lambda Player wants to "pickup" a entity. For example, healing with a medkit and gaining armor by armor battery*

Called when all default pickup functions have been loaded. Use this hook if you want to add pickup support for a specific entity using `LambdaPlayers_AddItemPickup()`

See lambdaplayers/autorun_includes/server/globals.lua


***
### `LambdaOnVoiceTypesRegistered`
$\color{white}\textsf{\normalsize Must be Shared!}$

Called when all default voice types ( idle, kill, death, ect ) have been registered and before the file system has loaded them. Use this hook if you want to create custom voice types using  `LambdaRegisterVoiceType()`. 

See lambdaplayers/autorun_includes/shared/d_registervoicetypes.lua



***
### `LambdaOnRegisterSWEPS`
$\color{white}\textsf{\normalsize Must be Shared!}$

Called when SWEPs are being registered to Lambda's weapons. Use this hook if you want to add support for a specific base or weapon using `LambdaRegisterSWEP()`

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

Called when the addon adds Key Words to the valid list of key words. Use this hook if you want to add custom Key Words with `LambdaAddTextChatKeyWord()` See autorun_includes/shared/lambda_textchatkeywords.lua



***
### `LambdaGetDisplayColor( Entity lambda, Player ply )`
$\color{white}\textsf{\normalsize Must be Shared!}$

*ply is the Player we are getting the Color for*

Called when the addon wants to get the Display Color for a specific Lambda Player. Return a `Color()` to be used as a override


# Lambda Player Addon Hooks

*The hooks below can be used to add onto certain features of the lambdas*


***
### `LambdaOnUAloaded`
$\color{#03a9f4}\textsf{\normalsize Server-Side}$

*Universal Actions or UActions are functions that randomly get called during a Lambda's life. Example of a UAction being weapon switching.*

Called when all default UActions have been made. Use this hook if you want add a function to the UActions with `AddUActionToLambdaUA()` 

See lambdaplayers/lambda/sv_x_universalactions.lua


***
### `LambdaOnToolsLoaded`
$\color{white}\textsf{\normalsize Must be Shared!}$

Called when all default tools are loaded. Use this hook if you want to add custom tools with `AddToolFunctionToLambdaTools()` 

See lambdaplayers/autorun_includes/shared/lambda_toolguntools.lua


***
### `LambdaOnEntLimitsCreated`
$\color{white}\textsf{\normalsize Must be Shared!}$

*Entity limits can help limit a certain type of entity or range of entities. This should be used in conjunction with Tool gun tools that spawn entities or Build functions that spawn untracked entities*

Called when all default Entity Limits have been created. Use this hook if you want to make custom entity limits with `CreateLambdaEntLimit()` 

See lambdaplayers/autorun_includes/shared/lambda_entitylimits AND lambdaplayers/lambda/sv_entitylimits.lua


***
### `LambdaOnBuildFunctionsLoaded`
$\color{white}\textsf{\normalsize Must be Shared!}$

*Build functions are functions that are called when a lambda player wants to build/spawn something. For example, prop spawning is used by this*

Called when all default Building Functions have been loaded. Use this hook if you want to add custom building functions with `AddBuildFunctionToLambdaBuildingFunctions()` 

See lambdaplayers/autorun_includes/shared/lambda_x_buildingfunctions.lua


***
### `LambdaOnPersonalitiesLoaded`
$\color{white}\textsf{\normalsize Must be Shared!}$

*"Personalities" are functions that have chances ordered from highest to lowest applied to them. When a Lambda Player is in the idle state, each chance will be tested and if it succeeds, the function will run. Personalities are responsible for the decisions on building stuff or fighting*

Called when all default Personality types have been loaded. Use this hook if you want to create custom personality types with LambdaCreatePersonalityType() 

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

