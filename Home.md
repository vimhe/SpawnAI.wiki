Welcome to the SpawnAI wiki!

# How to  run example project .

 1.  Buy plugins "Advanced Weapon System", and download it  , Add to My Library on Fab
 2. Open Epic Game Launcher, Find Library, Refresh Fab Library, Find "AdvancedWeaponSystem" Install to Engine
 3. Open Unreal Project, Open Editor -> Plugins, Find "AdvancedWeaponSystem" and Enable it.
 4.  Open example map, and run

![image](https://github.com/user-attachments/assets/c7e1b51b-4b90-4fa2-8410-661e86cc167b)

# How to add weapon data.

1. Add weapon attack item hitter.

![image](https://github.com/user-attachments/assets/c1232283-667e-4159-916c-c9fb6214aace)

2. Add scene weapon Item to pick

![image](https://github.com/user-attachments/assets/52e6ac7e-644c-4c7e-8cab-9d39e0dc48d3)

ResID: find data in DT_Item by ResID.

3. Add NormalAttack Ability And Weapon Ability

![image](https://github.com/user-attachments/assets/d879bf1d-8260-400c-a76e-1f44b715ade4)
 
4. Open DT_WeaponData, add new weapon data, modify data

![image](https://github.com/user-attachments/assets/38a570fe-3af5-4735-b2d7-ef21e7af84e6)

Ability: Normal Attack corresponding skills
WeaponDetails: Weapon Common State,Battle State 
               Weapon Slot and weapon blueprint class 
 

# Blueprint Description

* Assets: Character|Weapon Skelemesh,Animation,Material
* Blueprints: PlayerCharacter, GameMode , GameplayAbility, Animation Montage
* Config: Ability,Character,Item,Weapon Data
* Input : Input Actions
* Map: Test Map

[Youtube](https://youtu.be/sfPZil5YYCY)
