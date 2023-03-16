## Introduction

Here you will find every hook you can use with `hook.Add()` to extend upon any of Lambda's Features

## Hooks

***
### `LambdaShowNameDisplay( Entity lambda )`
![client](https://user-images.githubusercontent.com/109770359/222978150-b767171a-9a9e-4b25-bc2f-f185a5f39d95.png)
$\textsf{\normalsize Client-Side}$

Called when the Local Player hovers over a Lambda to show their name display. Return false to prevent the default name display from rendering

***
### `LambdaOnProfileApplied( Entity lambda, Table profileinfo )`
![server](https://user-images.githubusercontent.com/109770359/222978161-9c94b691-d0d8-4773-b571-4f0ec1aef116.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda Profile is applied onto a Lambda Player. 

See function `:ExportLambdaInfo()` for profileinfo table structure



***
### `LambdaOnStartTyping( Entity lambda, String text, String texttype )`
![server](https://user-images.githubusercontent.com/109770359/222978168-9736ee81-f093-4564-a660-15dc646bb836.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda Player is about to type a message. Return a string to override the text

> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> This is only called when a Lambda Player naturally types a message and not by external means.

***
### `LambdaPlayerSay( Entity lambda, String text, Bool teamOnly )`
![server](https://user-images.githubusercontent.com/109770359/222978168-9736ee81-f093-4564-a660-15dc646bb836.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda Players sends a message in Text Chat. Return "" to block the message or return a non empty string to replace the text

***
### `LambdaGetDisplayColor( Entity lambda, Player ply )`
![shared](https://user-images.githubusercontent.com/109770359/222978437-1e47c10f-1c81-46e7-9631-76f10c4431bf.png)
$\textsf{\normalsize Must be Shared!}$

*ply is the Player we are getting the Color for*

Called when the addon wants to get the Display Color for a specific Lambda Player. Return a `Color()` to be used as a override


***
### `LambdaOnRealPlayerEndVoice( Player ply )`
![server](https://user-images.githubusercontent.com/109770359/222978224-b8444ade-c544-46e8-8958-d84a4d5beac7.png)
$\textsf{\normalsize Server-Side}$

Called when a Real Player stops talking in voice chat


***
### `LambdaOnDataUpdate`
![server](https://user-images.githubusercontent.com/109770359/222978223-76c68e96-1494-4eea-a9c3-6d8ab37ee8e7.png)
$\textsf{\normalsize Server-Side}$

Called when Lambda's data has been updated via console command


***
### `LambdaOnToolUse( Entity lambda, String toolname )`
![server](https://user-images.githubusercontent.com/109770359/222978233-5cc29648-ac8e-4027-96fa-65cdfb450a7e.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda is about to use a tool gun tool. Return true to block the tool from being used



***
### `LambdaOnUseBuildFunction( Entity lambda, String buildfuncname )`
![server](https://user-images.githubusercontent.com/109770359/222978233-5cc29648-ac8e-4027-96fa-65cdfb450a7e.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda is about to use a building function such as spawning a prop. Return true to block the function from being used


## Lambda Player Addon Hooks

*The hooks below can be used to add onto certain features of the lambdas*

***
### `LambdaOnKilled( Entity lambda, CTakeDamageInfo info, Bool isSilent )`
![server](https://user-images.githubusercontent.com/109770359/222978236-6d3212f8-9be9-4237-9dbf-66bb36436fd2.png)
$\textsf{\normalsize Server-Side}$

*isSilent is when Lambda dies without creating a ragdoll, weapon prop, killfeed and making a death sound*

Called after the `LambdaOnPreKilled` hook when a Lambda Player is killed. This hook can be used to add onto the ENT:OnKilled() hook each Lambda Player has


***
### `LambdaOnPreKilled( Entity lambda, CTakeDamageInfo info, Bool isSilent )`
![server](https://user-images.githubusercontent.com/109770359/222978236-6d3212f8-9be9-4237-9dbf-66bb36436fd2.png)
$\textsf{\normalsize Server-Side}$

*isSilent is when Lambda dies without creating a ragdoll, weapon prop, killfeed and making a death sound*

Called before the `LambdaOnKilled` hook when a Lambda Player is killed. Returning true will prevent Lambda from dying


***
### `LambdaOnInjured( Entity lambda, CTakeDamageInfo info )`
![server](https://user-images.githubusercontent.com/109770359/222978239-76bce08b-a2c2-4312-a2ee-62baa6809892.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda Player takes damage. Return true to completely block damage.


***
### `LambdaOnOtherKilled( Entity lambda, Entity victim, CTakeDamageInfo info )`
![server](https://user-images.githubusercontent.com/109770359/222978252-49f54cb4-d2ba-418f-9cac-4f081f299d38.png)
$\textsf{\normalsize Server-Side}$

Called when someone that is not the Lambda Player dies. This hook can be used to add onto the ENT:OnOtherKilled() hook each Lambda Player has



***
### `LambdaOnOtherInjured( Entity lambda, Entity victim, CTakeDamageInfo info, Bool tookdamage )`
![server](https://user-images.githubusercontent.com/109770359/222978256-53f848cc-2c75-4d5c-9caa-199c7579fabb.png)
$\textsf{\normalsize Server-Side}$

Called when someone that is not the Lambda Player takes damage.



***
### `LambdaOnThink( Entity lambda, Entity lambdaWeaponEntity, Bool isDead )`
![shared](https://user-images.githubusercontent.com/109770359/222978265-5ffc348a-9cea-44a9-aecc-0cbb80d6e801.png)
$\textsf{\normalsize Server-Side and Client-Side}$

Called when a Lambda's ENT:Think() hook runs. This hook can be used to add onto the ENT:Think() hook each Lambda Player has


***
### `LambdaOnInitialize( Entity lambda, Entity lambdaWeaponEntity )`
![shared](https://user-images.githubusercontent.com/109770359/222978296-380156f0-2486-4ada-896c-426e90cd5b71.png)
$\textsf{\normalsize Server-Side and Client-Side}$

Called when a Lambda Player initializes. This hook can be used to add onto the ENT:Initialize() hook each Lambda Player has



***
### `LambdaAIInitialize( Entity lambda )`
![server](https://user-images.githubusercontent.com/109770359/222978299-19ca070b-4337-4ef2-8e72-1e2654d11955.png)
$\textsf{\normalsize Server-Side}$

*This is called by the `ENT:RunBehaviour()` hook*

Called when a Lambda Player's AI Initializes and begins to run their states. Called after `LambdaOnInitialize`



***
### `LambdaOnStuck( Entity lambda, Number stucktimes )`
![server](https://user-images.githubusercontent.com/109770359/222978305-da3467d8-15f6-4176-bf15-7f87ce2d8624.png)
$\textsf{\normalsize Server-Side}$

*stucktimes is a variable that holds how many times the Lambda Player got stuck within the last 10 seconds + now*

Called when a Lambda Player gets stuck. This hook can be used to make a custom unstuck function. Return "stop" to make the Lambda Player give up in their path or return "continue" to make the Lambda Player continue down their path


***
### `LambdaOnNoclip( Entity lambda, Bool DesiredState )`
![server](https://user-images.githubusercontent.com/109770359/222978316-12cc8fc6-8609-43e7-a8d2-7eaa7bfc0a14.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda Player wants to change their NoClip state. If DesiredState = true, the Lambda Player wants to noclip. If false, the Lambda Player wants to exit noclip. Return true to completely block the event


***
### `LambdaOnRemove( Entity lambda )`
![shared](https://user-images.githubusercontent.com/109770359/222978331-60acfc55-4db0-49d3-9cfc-a3e9b1379941.png)
$\textsf{\normalsize Server-Side and Client-Side}$

Called when a Lambda Player is removed from the game.

***
### `LambdaCanTarget( Entity Lambda, Entity Target )`
![server](https://user-images.githubusercontent.com/109770359/222978335-e75d38f8-142a-4310-85a7-f1c2351b1946.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda Player wants to know if they can attack someone. Return true to make them not attack the target


***
### `LambdaCanSwitchWeapon( Entity lambda, String weaponclass, Table weapondata )`
![server](https://user-images.githubusercontent.com/109770359/222978344-4e6c92d8-5c85-4166-9c65-df718b1c6af2.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda Player wants to switch to a certain weapon. Return true to prevent them from switching to the provided weaponclass. 
> $\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Note}$ <br>
> This is only called by `:SwitchToRandomWeapon()` and `:SwitchToLethalWeapon()`


***
### `LambdaOnBeginMove( Entity lambda, Vector goalposition, Bool isonnavmesh )`
![server](https://user-images.githubusercontent.com/109770359/222978354-8b81c670-0ab3-4567-b818-b9014b8ed51c.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda Player starts moving to a position



***
### `LambdaOnLandOnGround( Entity lambda, Entity ent )`
![server](https://user-images.githubusercontent.com/109770359/222978358-323df241-eb1a-4f57-b302-d378b7a53787.png)
$\textsf{\normalsize Server-Side}$

*ent is the entity we landed on*

Called when a Lambda Player lands on the ground


***
### `LambdaOnLeaveGround( Entity lambda, Entity ent )`
![server](https://user-images.githubusercontent.com/109770359/222978361-92a5a19d-9fc0-4462-9f8e-52655c62fb15.png)
$\textsf{\normalsize Server-Side}$

*ent is the entity the Lambda "jumped" from*

Called when a Lambda Player leaves the ground



***
### `LambdaPreRecreated( Entity lambda )`
![server](https://user-images.githubusercontent.com/109770359/222978366-0638f75d-1d16-4097-a79b-0ba893c8601b.png)
$\textsf{\normalsize Server-Side}$

Called before a Lambda Player is gonna be removed and recreated. Return true to prevent a copy of the lambda from spawning. Called before `LambdaPostRecreated`


***
### `LambdaPostRecreated( Entity newlambda )`
![server](https://user-images.githubusercontent.com/109770359/222978378-b8b7a1ad-ce00-489e-8c32-5cd95af3ad0c.png)
$\textsf{\normalsize Server-Side}$

Called after a Lambda Player is recreated. Called after `LambdaPreRecreated`


***
### `LambdaFootStep( Entity lambda, Vector steppos, Number mattype )`
![server](https://user-images.githubusercontent.com/109770359/222978382-92f1d406-a112-41e7-af13-5a012381e00d.png)
$\textsf{\normalsize Server-Side}$

*for mattype, see https://wiki.facepunch.com/gmod/Enums/MAT*

Called before a Lambda Player plays their footstep sound. Return true to block the default footstep sounds


***
### `LambdaOnRespawn( Entity lambda )`
![server](https://user-images.githubusercontent.com/109770359/222978387-01a79470-b99a-4e72-9d4a-d9fc37cbfd3c.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda player respawns



***
### `LambdaOnPickupEnt( Entity lambda, Entity pickupent )`
![server](https://user-images.githubusercontent.com/109770359/222978394-b5ec3e58-4748-457c-b194-96ed6f2bd548.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda picks up a entity such as picking up a medkit and healing or picking up a armor battery and gaining armor


***
### `LambdaOnSwitchWeapon( Entity lambda, Entity wepent, Table weapondata )`
![server](https://user-images.githubusercontent.com/109770359/222978408-b0bdf77a-7e2c-4152-a954-371689d090c2.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda switches to a new weapon

***
### `LambdaOnAttackTarget( Entity lambda, Entity target )`
![server](https://user-images.githubusercontent.com/109770359/222978414-4a4b94c7-5b2e-44ad-bc1a-bc454748e3ce.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda begins to attack someone. Return true to prevent Lambda from attacking


***
### `LambdaOnJump( Entity lambda )`
![server](https://user-images.githubusercontent.com/109770359/222978420-7f284d0f-426e-445a-a022-f3904952fffd.png)
$\textsf{\normalsize Server-Side}$

Called when a Lambda is attempting to jump. Return true to prevent Lambda from jumping


***
### `LambdaOnChangeState( Entity lambda, String oldState, String newState )`
![server](https://user-images.githubusercontent.com/109770359/222978420-7f284d0f-426e-445a-a022-f3904952fffd.png)
$\textsf{\normalsize Server-Side}$

*oldState is a state Lambda is currently in; newState is a state Lambda is changing to*

Called when a Lambda is trying to change its state. Return true to prevent Lambda from changing state