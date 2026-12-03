# Building for SteamDeck - Task 7
# Name: Zuzanna Pawelczyk
# ID: 2506784
## To see the Write Up for Task 3 open Main instead, for Task 4 open the Task 4 branch

As I already made sure to anchor all my widgets and ui, it scaled all correctly for the steamdeck, I only had to slightly alter a few sizing to me more accessible to read on a smaller screen. As well as making all the widget buttons be accessible with the joystick by making the controller focus on the buttons when the widgets are created. 

An example of how the game fits the screen in its entirity:

![](Images/Steamdeckexample.png)

Example of the ui working with the gamepad:

![](Images/Gamepad.gif)

As I am reusing a game I already worked on prior I added a new mechanic ontop of my already made game, I wanted to add the ability for the player to switch between the already existing sword and a gun to shoot the barrels instead. I made a gun with the modelling in unreal and then made it a skeletal mesh in unreal and added a muzzle socket so that I could use it to create a line trace as the shooting like I have done plenty times before. For some reason i ran into an issue where it wouldnt shoot straight so i made a seperate invisible static mesh to use as the socket and that fixed it so the player shoots straight.

My plan was to make the back steamdeck buttons to be the buttons that switch between the sword and the gun, so I wired the steamdeck back buttons to the keyboard buttons "1" and "2" and then wired the input action in Unreal to "1" and "2". I also wired the switching weapons button to a separate gamepad button so that the game is still playable on a normal gamepad, along with the steamdeck's unique buttons and the keyboard having "1" and "2".

The button binds on the Steamdeck:

![](Images/Steambuttons.png)

The button binds in Unreal:

![](Images/Inputbindings.png)

Examples of the gameplay with the switching weapons and shooting:

![](Images/GameplayExample.gif)

![](Images/Gameplayexample2.gif)

I had to make the barrels larger so that the player has an easier time hitting them.

The performance stats with a zoomed in version to read easier:

![](Images/FpsCpuGpustats.png)
![](Images/ZoomIn.png)

## Resources

I used the water ripples texture from the Unreal Starter Content, and added the StarterContent Unreal Engine folder from 5.6.
![](Images/image11.png)

All the models for the scenery like the houses, the land materials, barrels, and decoration come from FANTASTIC - Village Pack by Tidal Flask Studios on FAB. 
https://fab.com/s/010701ba1e37
![](Images/Image.png)

The model for the sword swung by the player came from Sword Quixel Megascans on FAB. 
https://fab.com/s/e27722081ab5
![](Images/image1.png)

The model for the NPC is from Stylized NPC - Peasant Nolant (DEMO) by Winged Boots Studio on FAB. 
https://fab.com/s/f30cad5e0011
![](Images/Image2.png)

Attacking animation used by the player is from Mixamo. (Sword Slash) as well as the unused gun holding/walking animation which i replaced with built in unreal animations.
https://www.mixamo.com/