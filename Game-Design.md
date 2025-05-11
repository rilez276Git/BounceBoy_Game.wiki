# Game Design #
This section of the wiki will outline:
- Design theory of game 
- Mechanics 
- Level Design

## Design Theory ##

### Core Game Pillars ###
The core game pillars of Bounce Boy are:
- Top down perspective.
- Action strategy gameplay.
- Wacky style and aesthetics.

### Gameplay and Flow ###
The design principles for level structure will be specified more in depth below but the ultimate goal of each level is:
- Maximum player engagement
- Constant player Movement
- Emphasis on pushing speed and intensity from player.


## Bounce Boy Mechanics ##
### Movement ###
The player can move Bounce Boy forward, back, left, and right along the horizontal axis using the WSAD keys respectively.

### Dash ###
The player can make Bounce Boy dash in the direction he is currently moving by pressing the space bar. When dashing, bounce boy covers a significant distance quickly and is able to jump over gaps in the floor without falling in. 

### Kick ###
Bounce boy can defensively kick away incoming projectiles. Bounce Boy can deflect incoming projectiles (both enemy's and his own) by facing the incoming projectile and pressing the right mouse button which executes the kick mechanic. The deflected projectile will travel back directly from the direction it came. The kick has a cool down function between kicks. This cool down time is displayed on the players HUD. 



### RTS Canon ###
Towards the end of the tutorial levels, Bounce Boy acquires the RTS (Return to Sender) Canon. The RTS Canon is a personal use, shoulder rested canon which fires WOW packages at lethal velocity. The RTS canon requires a charge up before firing its package projectiles. To charge up the RTS Canon, players hold down the left mouse button. Packages fired from the RTS canon have the ability the bounce off walls and solid services and always travels along the horizontal axis. The amount of times a package projectile bounces before breaking is determined by the length of time the charge up phase is held.

<img src="https://github.com/user-attachments/assets/e11d1a8e-9317-49af-a2d5-e86e7281e2a8" width="960" height="540"> 

> RTS Canon Model.

Number of bounces per charge up time:

- If charge time is held for:           (all numbers in seconds)
    - 0 < Charge Time < 1: No projectile fired (charge time insufficient).
    - 1 < Charge Time < 2: Projectile fired, one bounce.
    - 2 < Charge Time < 3: Projectile fired, two bounces.
    - 3 < Charge time: Projectile fired, three bounces.


### Damage ###
Bounce Boy takes damage if he is hit by any projectile (including his own projectiles and ones fired by enemies). If Bounce Boy takes any damage at all, he dies immediately and the game is over, restart from last checkpoint. 


## Enemy Mechanics ##

### Static Turret ###
The Static Turret is a stationary turret which cannot move from its fixed position. The Turret has a head with a canon which can rotate 360 degrees. When the player is in range, the turret will always aim and shoot at the player. The Static Turret's canon has a one second cool down between shots. The Static Turret's projectiles can bounce once before destroying itself on collision with second object. The Static Turret is destroyed when it is hit by any projectile (including Bounce Boy's and its own). 

> Static Turret Model Seen Below Under Mohawk Tanks

### Hidden Turret ###
The Hidden Turret operates exactly the same as the Static Turret described above aside from one key difference. The Hidden Turret has two states, deactivated and activated. The Hidden Turret always starts in the deactivated state. In the deactivated state, The Hidden Turret sits below the floor under an inconspicuous trap door. When Bounce Boy comes within close range of a Hidden Turret, it will enter its activated state. When the Hidden Turret enters its activated state, it springs from the floor and comes visible to the player. From here on in, the Hidden Turret functions the same way as the Static Turret. Once the Hidden Turret is in its Activated State, it will never revert back to its deactivated state.

> Hidden Turret model is still in concepting phase.

### Mohawk Tanks ###
The Mohawk Tanks are the most common moving enemy type. Mohawk Tanks are only able to move on the horizontal axis. They do not have a dash or jump ability. Much like Turrets, the Mohawk Tank will be destroyed when hit by any projectile (whether it be their own, a comrades, or Bounce Boy's). The Mohawk Tank has a single, forward facing fixed canon which can fire one projectile at a time in between a one second cool down. Projectiles fired by the Mohawk Tank can bounce once. When in range of their sensors, Mohawk Tanks will always move towards and fire at Bounce Boy. To stop them from overcrowding Bounce Boy, the tanks will always stop a short distance away from Bounce Boy. 

<img src="https://github.com/user-attachments/assets/c51db6d5-02a2-45cb-a1de-4c4a2976d5d1" width="960" height="540">

> Back row: Mohawk Tank Models. Front Row: Turret Models.

### Splitter Tank ### 
The Splitter Tank is very similar to the Mohawk Tank with a few key differences. Much like the Mohawk Tank, the splitter tank can move in any direction along the horizontal axis, and will be destroyed when hit by any projectile. Splitter Tanks will also always move towards Bounce Boy and stop at a close range distance away. However, unlike Mohawk Tanks, Splitter Tanks feature two fixed canon barrels; one barrel faces forward left at 45 degrees, and the other forward right on 45 degrees. The barrels each fire independently and staggered from one another. Each barrel respectively has a one second cool down before firing again. Each projectile fired can bounce once. 

> Splitter Tank model is still in concepting phase.

## Level Design ##

### Core Principles ###
- Each level is completely flat and has no changes in elevation i.e. no ramps or lifts up and down.
- The walls of each level run directly north to south or, east to west or, on a 45 degree angle relevant to the first two mentioned angles.  
- As players move through levels, they will always progress in a combination of north, west and east directions. Players will never be ushered to move back in the south direction from where they came. 
- The walls of each level must be extruded high enough so that they are above the camera's perspective. the player should never seen the top of a wall in game. 

![Aiden_LevelDesign_Example wall structure](https://github.com/user-attachments/assets/35779728-d8f4-4806-9984-0cafb73acb8b)
> Small map example demonstrating accepted wall angles.

### Conveyer Belts ###
Conveyer Belts in Bounce Boy act the same as real life conveyer belts. When above ground, conveyer belts appear as rectangular prisms with rounded ends. Conveyer belts in Bounce Boy do not change position. Usually situated at ground level, any object that sits on top of a conveyer belt will move in the direction that the belt is moving. The conveyer belt can operate at different speeds depending on the needs of the level.

![Screenshot 2025-05-11 174928](https://github.com/user-attachments/assets/a68e159c-58f3-478e-ace0-8394945e0c5e)

> Several Purple Conveyer Belt Models Shown in the Floor

### Switches ###
Switches in Bounce Boy are used to activate various mechanisms. Once toggled on, switches will stay on until toggled off, and vice versa. The switch can be toggled by shooting projectiles at it. All projectiles (including enemies) can toggle switches. The appearance of a switch is very similar to that of a old timey train junction controller lever. 

![Screenshot 2025-05-11 175207](https://github.com/user-attachments/assets/4d54df65-c700-425e-8bbf-cc0d4f535090)

> Switch Model.

### Buttons ###
Much like Switches, Buttons are also used to activate mechanisms. Buttons are also activated by firing projectiles at them (both Bounce Boy's and enemies). Unlike Switches, Buttons will only stay activated for a limited period of time once triggered. After this time, the button resets back to its deactivated state. 

![Screenshot 2025-05-11 175049](https://github.com/user-attachments/assets/c603add1-02f4-4e4a-8074-1d09e16e6076)

> Button Model.

### Doors ###
Doors in Bounce Boy are used to seperate the different sections in levels. Doors can be opened in levels by players triggering collision boxes, activating switch and button puzzles or, clearing a room of enemies (which ever condition is required by the game). To force progression through levels, doors will generally shut behind players as they enter a new room. 

### Exploding Objects ###
Some static objects in Bounce Boy have the ability to explode when hit with projectiles. These objects can be identified by having a primarily red colour scheme (shocker we know!). Any enemies, players or destructible objects in the immediate vicinity of an exploding object will take damage and be destroyed. Exploding objects can either be used as an offensive opportunity (such as shooting them to blow up nearby enemies) or as a level progression tool (eg shooting an exploding object to clear other objects blocking a hallway). 

### Fabricators ###
Fabricators refer to machines which spawn endless amounts of mobile enemies for Bounce Boy to fight in levels. Fabricators are always located on walls at floor level. Fabricators produce an endless amount of enemies, one at a time, in between cool down periods. The length of the cool down period between spawns varies based on the level's needs. Fabricators have the ability to spawn both Mohawk and Splitter Tanks and will alternate between the two in a random fashion.  Fabricators can be shut down by shooting projectiles at the control panel located next to them. 

![Screenshot 2025-05-11 175110](https://github.com/user-attachments/assets/8ac222f6-d24e-4856-b86f-0d5b6678b298)

> Pink Fabricator Fabricator Model which has just produced a placeholder Mohawk Tank.

## In Game UI ##


Bounce Boy's in game UI features:

- A kick (currently block) cool down.
- A Charge up bar for the RTS Canon.
- A cool down bar for the RTS Canon.
- A dash cool down.

** Game UI is currently place holder and is subject to change **
![Screenshot 2025-05-11 175754](https://github.com/user-attachments/assets/89ae8d99-5f6c-415d-94e3-adf53882a2ce)

> Current UI Placeholder.






