# Introduction
Here you will find documentation of all the functions you can use within your addons to Lambda Players. But first, we must do something before you can use any of the functions below.

Recently, Lambda Players has been updated to handle external addons differently. Previously, hooks was used to allow access to Lambda's global functions and ensuring they exist. Now the update has removed some of said hooks and instead will require addons to place their Lua files in a certain file path so the Lambda Players addon can include them after the base lua files have been included.

You must have this file path in your external addon if you wish to be able to use these functions in your lua files. This is to ensure the functions exist.

`ADDONNAME/lua/lambdaplayers/extaddon` After this point you can add either of the 3 following folders: `server`, `shared`, `client`. Each folder is dedicated to a certain "realm" so pick whatever suits your needs. Typically you will be just using shared since most functions require that. Now you can place your lua files in whatever folder you created and your addon will now be able to access Lambda's functions. 

Here's a example: 
![image](https://user-images.githubusercontent.com/109770359/215017224-be19cd50-c6a9-4ff8-ac99-e86b015e7e0d.png)
