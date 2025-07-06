## Details Page - Creating Details For The Sideop
After clicking "Next >>" button on the Setup Page, SOC will display the Details Page. The Details Page reads the CP Name and Locational Data textboxes from the Setup Page and lists it as editable boxes. Boxes can be added and removed by returning to the Setup Page and editing the setup information.

![](https://camo.githubusercontent.com/2562ba8704dc8df1e6c0e0b060ad07d3de7b2331d5eee993d362e72f29ca6f68/68747470733a2f2f73746174696364656c69766572792e6e657875736d6f64732e636f6d2f6d6f64732f313039312f696d616765732f3537312f3537312d313735313731323332342d313332333538303431392e706e67)

* **Target Objective Types**: If the boxes of a detail column can be used as sideop targets, a combo box will be displayed at the top of the panel, known as the column's Objective Type. This combo box will allow the user to determine how the player must handle targets of that detail column. Unlike the vanilla game, these objective types can vary from column to column, to improve sideop variety (Ex: Rescue the prisoner and assassinate the colonel).
  * ELIMINATE: The player must either extract or kill the targets. Either way will count towards the objective. (Ex: Eliminate the Heavy Infantry is an elimination-type sideop).
  * RECOVERED: The player is required to extract the target. If the target dies, it will count against the objective. (Ex: Prisoner Extraction is a recovered-type sideop).
  * KILLREQUIRED: The target must be killed. If the target is extracted, it will count against the objective. This is a new Objective Type, not found in the vanilla game.
* It should be noted that, even if these objectives are completed or failed, _the sideop is not necessarily over unless it has been scripted to end_, which is handled on the [next menu page](https://github.com/morbidslinky/SOC/wiki#step-3-scripting-page---creating-custom-scripts-for-the-sideop).

There are several different types of detail boxes:
* **New Enemies**: These boxes list new 'quest' enemies (8 total) which can be spawned into the encampment for a Sideop. These boxes will only appear on the Details Page if you have selected a CP Name on the Setup Page.
  * Soldier SubType: Determines the appearance of the sideop's enemies. 
    * In Afghanistan, the user can choose between SOVIET_A and SOVIET_B. SOVIET_A are Soviet soldiers who wear mostly green and tan uniforms, whereas SOVIET_B wears black and blue uniforms. 
    * In Africa, the user can choose between the different Private Forces soldiers, PF_A, PF_B and PF_C. PF_A are CFA Soldiers, PF_B are ZRS Soldiers and PF_C are Rogue Coyote soldiers.
  * Spawn: Determines whether the new soldier will be added to the sideop.
  * Is Target: Determines whether the soldier will be a target objective for the sideop.
  * Balaclava: Determines whether the soldier will wear a balaclava (limit 8 per sideop).
  * Is Zombie: Determines whether the soldier is a parasite-zombie.
  * Sneak Route: Determines the route of the soldier when the CP is not aware of the player's presence.
  * Caution Route: Determines the route of the soldier when the encampment is on alert.
    * *note* The listed routes have undescriptive names (ex: rt_powerPlant_d_0000). Unfortunately, the user cannot yet preview the routes without checking them in-game. For more information on routes, read '[Enemy Routes Guide](https://github.com/Morbidslinky/SOC#enemy-routes-guide)'.
    * Multiple soldiers can share the same route. They will patrol together during the sideop.
    * If the user has specified a route file on the Setup Page, the file's route names will appear on the Caution and Sneak route lists. Route names are hashed, and without a route name dictionary, would appear as a string of numbers (Ex: 2036843189). A dictionary is provided within the SOCassets, but not every route name has been unhashed. This means that the route lists may contain a sum of unhashed route names, depending on the selected route file. Nonetheless, soldiers can still be assigned to "number routes" without issues.
  * Gear | Tactics: Determines what equipment the soldier will wear, as well as their combat preparedness (ex: enemies with MG will have machine guns equiped, and enemies with FULTON_SPECIAL will shoot at fulton balloons). 
  * Heavy Armor: Determines whether the soldier is wearing riot gear (limit 8 per sideop).
    * Riot Gear soldiers cannot also wear balaclavas or different Body appearances.
  * Body: Determines the appearance of the soldier.
    * Body names marked with 'unq' are unique outfits, such as the soldiers with berets or special uniforms. Check out Infinite Heaven's appearance notes on the body names by opening the MGS_TPP directory with Infinite Heaven installed, then navigating to \mod\modules\InfBodyInfo.lua.
  * Staff Type: Determines the Mother Base team that the soldier will be best suited for.
  * Skill: Determines the soldier's unique skill.

* **Existing Enemies**: Enemies that are already patrolling the encampments (specifically, the `Quest CP` that was selected on the Setup menu) can be retooled for sideops, in the same ways that New Enemies can be spawned.
  * Customize: Customizing an existing soldier will allow the user to retool the selected soldier for the sideop. The soldier will otherwise follow their normal routes with their default attributes.

* **Enemy Helicopter**: A helicopter can be reserved to a sideop as of SOC 0.6.0. Like enemy soldiers, a helicopter can be assigned a route, which it will follow while the player is within the sideop active area.
  * Spawn: Determines whether the helicopter will appear during the sideop.
  * Is Target: Determines whether the helicopter will be a target objective for the sideop.
    * Due to the nature of enemy helicopters, there is only one target objective type available: KILLREQUIRED.
  * Class: Determines the color and health of the spawned vehicle.
  * Route: Determines the route which the helicopter will patrol during the sideop.
    * Helicopter routes are relatively rare in MGSV:TPP. By default, SOC has a small selection of helicopter routes for large enemy outposts. These routes were originally used as outpost assault routes (Red LZs), but are repurposed for enemy helicopters.
    * The helicopter panel will not appear if SOC does not contain a route for the selected CP *and* the player has not selected a route file for the sideop.
    * If a route file is selected on the Setup Page, that file's route names will be available to choose from for the Helicopter route. Note that helicopters can technically use soldier routes, but it is highly recommended that the user chooses helicopter-specific routes (so the helicopter will not tread through the ground during its patrol). For more information on routes, read '[Enemy Routes Guide](https://github.com/Morbidslinky/SOC#enemy-routes-guide)'.
    
* **Walker Gears**: As of SOC 0.6.0, customized Walker Gears can be spawned into sideops (with certain limitations).
  * Coordinates: Determines the X, Y, Z coordinates of the Walker Gear.
    * When placing a walker gear, the user should be certain that they are well-within the boundaries of the Quest Area. Walker Gears were not originally designed for Sideops, and because of this, Walker Gears could not be auto-fultoned when the player reaches the Quest Area boundary, which causes loading issues. To combat this, Walker Gears are now scripted to teleport back to the Quest Area boundary if the player attempts to ride the Walker out of the sideop.
    * Note: Quest-specific Walker Gears are not designed to work alongside Infinite Heaven's "Walker Gears in Free Roam" option. It is recommended that players turn off the Infinite Heaven feature before playing a sideop which uses Walker Gears.
  * Rotation: Determines the direction that the Walker Gear will be facing. The rotation is in degrees.
  * Is Target: Determines whether the Walker Gear is a target objective.
  * Enemy Pilot: Assigns one of the 8 New Enemies to ride the Walker Gear.
    * Note: The assigned pilot must be spawned in order for them to ride the Walker Gear.
    * Warning: Walker Gears, like helicopters, use rare and specific routes. If the soldier riding the walker gear is assigned to a non-walker-gear route, they will likely dismount from the Walker Gear as soon as they reach their second route node. It is recommended that walker gears are not assigned pilots, unless the user is certain that the route is designed for Walker Gears. For more information on routes, read '[Enemy Routes Guide](https://github.com/Morbidslinky/SOC#enemy-routes-guide)'.
  * Paint Type: Assigns the Walker Gear a faction-specific paint job. Purely aesthetic.
  * Weapon: Determines the primary weapon for the Walker Gear. The user can choose between the gattling gun or the homing rocket launcher.

* **Prisoners**: Prisoner boxes are added by inputting coordinate sets into the Prisoner Locations textbox on the Setup Page. A hostage will be placed at every coordinate set in the textbox.
  * Body: Determines the body type and gender for all prisoners.
  * Interrogate For Whereabouts: Determines whether the player can interrogate an enemy soldier for the whereabouts of the prisoner(s).
  * Coordinates: Determines the X, Y, Z coordinates of the prisoner.
  * Rotation: Determines the direction that the prisoner will be facing. The rotation is in degrees.
  * Is Target: Determines whether the prisoner is a target objective.
  * Untied: Determines whether the prisoner is untied and sitting upright.
  * Injured: Restricts the player from fultoning the prisoner.
  * Scared: Determines how the prisoner will act. ALWAYS scared prisoners will always be shaking and snivelling after being untied, whereas NEVER scared prisoners will remain sitting upright even during gunfights.
  * Language: Determines the language that the hostage will speak.
    * Female prisoners can only speak english, however Male prisoners can speak english, russian, pashto, kikongo and afrikaans.
  * Staff Type: Determines the Mother Base team that the prisoner will be best suited for.
  * Skill: Determines the prisoner's unique skill.

* **Heavy Vehicles**: The user can spawn heavy vehicles by inputting coordinate sets into the Vehicle Locations textbox on the Setup Page. Unfortunately, spawned vehicles cannot be entered by the player or enemy soldiers. Note: 
  * Coordinates: Determines the X, Y, Z coordinates of the vehicle.
  * Rotation: Determines the direction that the vehicle will be facing. The rotation is in degrees.
  * Is Target: Determines whether the vehicle is a target objective.
  * Vehicle: Determines what type of vehicle will spawn.
  * Class: Determines the color and health of the spawned vehicle.

* **Animals**: Animal boxes are added by inputting coordinate sets into the Animal Cluster Locations textbox on the Setup Page. A cluster of animals will be placed at every coordinate set in the textbox.
  * Coordinates: Determines the X, Y, Z coordinates of the animal cluster.
  * Rotation: Determines the direction that the animal cluster will be facing. The rotation is in degrees.
  * Animal: Determines the type of animal cluster that will spawn at the coordinates.
  * Count: Determines the number of animals which will spawn at the coordinates.
  * Is Target: Determines whether one of the animals in the cluster is a target objective.
  * Type ID: Gives the animal cluster a specified type ID, to avoid conflicting with existing animals near the sideop.
    * Generally, the user should use TppNubian/TppJackal type IDs in Afghanistan, and TppGoat/TppWolf IDs in Africa to avoid conflicting with the preexisting animals and their animal IDs. **A conflict will result in missing animals and game crashes, so it is very important to assign the proper animal ID. The user should be certain of any animals that spawn within the quest area and spawn animals accordingly.**

* **Dormant Items**: Dormant Items are items like guns, ammunition and innactive support weapons which the player can pick up and use during gameplay. The user can spawn dormant items by inputting coordinate sets into the Item Locations textbox on the Setup Page.
  * Coordinates: Determines the X, Y, Z coordinates of the item.
  * Rotation: Determines 3D space rotation of the item. The rotation is in [Quaternion format](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-17-quaternions/).
  * Is Target: Determines whether the user must collect this item in order to complete the sideop. 
    * Note: Only works with weapons. Support weapons can theoretically be picked up automatically if the player already has that support weapon equipped. Due to game limitations, this does not count as a pick up.
    * Note: Due to the nature of dormant items, there is only one target objective type available: RECOVERED.
  * Item: Determines what item will spawn at the coordinates.
    * Items with \_WP_ in their name are guns, \_SWP_ are support weapons, \_IT_ are items, \_AB_ are ammo boxes.
    * While most of the items on the list should work properly, some items may be bugged due to game limitations.
    * The items have undescriptive names. The user can check Tex's notes on the item names by opening the MGS_TPP directory with Infinite Heaven installed, then navigating to \mod\modules\InfEquip.lua.
  * Count: Determines the number of uses for items/support weapons. Guns are unaffected by the Count.
  * Boxed: Determines whether the item is contained in a weapon crate, similar to the Honey Bee mission.

* **Active Items**: Active Items, unlike dormant items, are already placed and armed prior to the player picking them up. Traps such as Directional Mines, Shock Decoys and Sleep Mines are Active Items. The player will earn heroism for disarming an Active Item. The user can spawn active items by inputting coordinate sets into the Active Item Locations textbox on the Setup Page. (Note: Active Items cannot be placed in a sideop if dormant items exist, and vice versa.)
  * Is Target: Determines whether the user must retrieve or destroy the item in order to complete the sideop.
    * Note: Active Items have all 3 Target Objective Types to choose from. RECOVERED requires the user to pick up the active item without triggering/destroying it. KILLREQUIRED requires the user to trigger/destroy the active item, and cancels the sideop if the item is picked up. ELIMINATE allows the player to pick up or trigger/destroy the item in order to complete the sideop.
  * Coordinates: Determines the X, Y, Z coordinates of the active item.
  * Rotation: Determines 3D space rotation of the item. The rotation is in [Quaternion format](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-17-quaternions/).
  * Active Item: Determines what active item will spawn at the coordinates.

* **Static Models**: Static models can be placed and used for both aesthetic and gameplay purposes, such as a wrecked helicopter or a barbed fence. The user can spawn models by inputting coordinate sets into the Static Model Locations textbox on the Setup Page.
  * Coordinates: Determines the X, Y, Z coordinates of the model.
  * Rotation: Determines 3D space rotation of the model. The rotation is in [Quaternion format](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-17-quaternions/).
  * Model: Determines what model will spawn at the coordinates.
    * a number of preset models are included with SOC by default. The user can add new models to the Model list by going to the SOC directory and navigating to assets\ModelAssets\, where they can add .fmdl and .geom files from the game. The .geom file is not required, but recommended.
    * a number of models will spawn above or below the origin of their coordinate. The user will need to compensate by manually adjusting the Y coordinate.

* **UAV Drones**: UAVs can be spawned into a sideop area to patrol and fight the player during combat alerts. The user can spawn UAVs by inputting coordinate sets into the UAV Drones Locations textbox on the Setup Page.
  * Coordinates: Determines the initial X, Y, Z coordinates of the drone.
  * Rotation: Determines the initial 3D space rotation of the drone. The rotation is in [Quaternion format](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-17-quaternions/).
  * Is Target: Determines whether the drone will be a target objective for the sideop.
    * Due to the nature of enemy UAVs, there is only one target objective type available: KILLREQUIRED.
  * Is Docile: With this enabled, the UAV drone will be marked as friendly and disregards the player.
  * Sneak Route: Determines the route which the helicopter will patrol during the sideop when the Command Post is not in alert.
    * UAV routes are very rare in MGSV:TPP, to my knowledge they don't exist at all in Afghanistan or Africa. The drones can use guard routes, but this will cause them to clip through the ground. If you plan to use a UAV, you'll need to follow [create a custom route for it in FoxKit](https://mgsvmoddingwiki.github.io/Creating_a_basic_custom_route/).
    * Also note from the [Using UAVs in Side-Ops guide](https://mgsvmoddingwiki.github.io/Using_UAVs_in_Side_Ops/#routeset), `Uavs use the edge node Move Slow, Move Normal, Move Fast and Move Very Fast. It may use a event node Wait Idle with just param0: 1 and param1: a unique number`
  * Combat Route: Determines the route which the UAV will patrol during the alert phase.
  * Weapon: Determines the damage of the machine gun attached to the UAV drone.
  * Armor Rank: Determines the base health of the drone.

* **Cameras**: Cameras can be (sparingly) spawned into sideops to surveil the area in front of it. The user can spawn cameras by inputting coordinate sets into the Camera Locations textbox on the Setup Page.
  * Coordinates: Determines the initial X, Y, Z coordinates of the camera.
  * Rotation: Determines the initial 3D space rotation of the camera. The rotation is in [Quaternion format](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-17-quaternions/).
  * Is Target: Determines whether the camera will be a target objective for the sideop.
    * Due to the nature of cameras, there is only one target objective type available: KILLREQUIRED.
  * Weapon: Determines whether the camera is equipped with a gun.

* **GeoTrap Shapes**: GeoTraps are a collection of invisible shapes placed on the map, mainly used for triggering scripted events when the PC or an NPC enters or exits the shape, which are particularly important for the Scripting Page, which comes after the Details Page. The user can spawn these shapes by inputting coordinate sets into the GeoTrap Locations textbox on the Setup Page. The [GeoTrap page on the Modding Wiki](https://mgsvmoddingwiki.github.io/GeoTrap/) provides this visualization:
![](https://mgsvmoddingwiki.github.io/assets/GeoTrap%20Visual.jpg)
  * Coordinates: Determines the X, Y, Z coordinates of the shape.
  * Rotation: Determines 3D space rotation of the shape. The rotation is in [Quaternion format](http://www.opengl-tutorial.org/intermediate-tutorials/tutorial-17-quaternions/).
  * Shape: Determines whether the trap will be shaped like a box or a sphere.
  * GeoTrap: Determines which GeoTrap that the shape is associated to. One GeoTrap can be associated to many shapes to form a more complex geometry for the trap, though one shape per trap will usually get the job done.
  * Scale: determines the X, Y, Z scale of the shape. Anecdotally, 3,3,3 is enough for the player to trigger a sphere on the ground, but note that the position of the player is tracked above the ground. A player crawling might trigger a trap that a player walking might not, for example.
  * Only Player Can Trigger: When disabled, NPCs can also trigger this trap when stepping through it.
    
### When the user has input all of their desired changes to the Details Page, they can click the "Next >>" button in the bottom right to continue to the Scripting Page for [Step 3](https://github.com/morbidslinky/SOC/wiki/Step-3:-Scripting), or "<< Back" to return to the Setup Page [Step 1](https://github.com/morbidslinky/SOC/wiki/Step-1:-Setup) before continuing. The Details changes will be saved, either way.
