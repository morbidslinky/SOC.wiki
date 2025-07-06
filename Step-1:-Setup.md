## Setup Page - Understanding The SOC Setup Page

Upon opening SOC.exe, the user is met with the Setup Page. This page prompts the user to fill in a number of forms which are required for a custom sideop.

![](https://camo.githubusercontent.com/7cbee506b80178a858593c5155785efd142db8fddd376e1f3443d52c16c555cb/68747470733a2f2f73746174696364656c69766572792e6e657875736d6f64732e636f6d2f6d6f64732f313039312f696d616765732f3537312f3537312d313735313731323331312d313530353931323030322e706e67)

* **.FPK Filename**: This is what the sideop will be named in the gamefiles. The user should think of a name which will be unique to the sideop.
  * Examples: MorbidQuest00, MorbidQuest01, ih_sheep_quest, ih_pilot_quest, Example_QuestName
* **Quest Number**: This quest number is how Infinite Heaven adds new sideops to the game. The quest number can range between 30103 and 39009. **Users should check which quest numbers have already been taken by other mod authors by opening the MGS_TPP directory with Infinite Heaven installed, then navigating to \mod\modules\InfQuest.lua. The user can pick any quest number they wish for testing purposes, but prior to publishing custom sideops to nexusmods, users should contact [Tinmantex](https://www.nexusmods.com/metalgearsolidvtpp/users/26892144) to reserve their quest numbers, which will then be recorded in InfQuest.lua.**
  * If the user is unsure of what to write to Tinmantex, simply tell him: "I am making a custom sideop(s), and I wish to reserve \<X Amount Of> Quest Numbers." He can tell you which numbers to use. 
* **Quest Map**: The Area of Operations for the sideop. The user can choose to create a sideop for Afghanistan, Central Africa or even Mother Base (with limitations).
* **Quest Area**: Quest Areas are fractions of the map where a single sideop is available. The user should choose the appropriate area that the sideop will be located within. 
  * Read '[SOC QuickMenu Guide](https://github.com/Morbidslinky/SOC#soc-quickmenu-guide)' for information about *how* to get the correct area name.
* **Quest CP**: This is the name of the enemy Command Post for the sideop. Each enemy encampment in MGSV has a CP which determines the alert status of the encampment's soldiers. SOC will draw enemy-related information from the selected CP, such as route names and pre-existing soldiers in the encampment.
  * Some CP names are rather self-explanitory (ex: afgh_powerPlant_cp refers to the Serak Powerplant in Afghanistan). Other CP names are more confusing (ex: mafr_pfCamp_cp refers to Nova Braga Airport in Central Africa).
  * Read '[SOC QuickMenu Guide](https://github.com/Morbidslinky/SOC#soc-quickmenu-guide)' for how to find an encampment's CP name.
* **Map Coordinates: X Y Z**: These are the ingame coordinates for the center of the side-mission circle that appears on the iDroid. The circle is aesthetic, and does not affect the actual gameplay aside from the pop-up UI which notifies the player upon entering the circle.
  * Read '[SOC QuickMenu Guide](https://github.com/Morbidslinky/SOC#soc-quickmenu-guide)' for how to get in-game coordinates.
* **Radius**: This determines the size of the side-mission circle that appears on the iDroid. The radius of a sideop is likewise aesthetic.
* **Route File**: As of SOC 0.6.0, the user can now specify a route file (.frt extension) to be utilized for the sideop. Route Files allow the user to assign routes which aren't normally used in freeroam.
  * The user can add new routes to the Route File list by going to the SOC directory and then navigating to SOCassets\RouteAssets\. Any .frt file placed into the RouteAssets directory will appear on the Route File list.
  * Creating new, custom route files is possible, albiet difficult and not user-friendly. Until custom route creation is more accessible, the user should search the vanilla game files to find routes which will suit their sideops. Read '[Enemy Routes Guide](https://github.com/Morbidslinky/SOC#enemy-routes-guide)' to learn how to find route files within the game archives.
  * [Sai/youarebritish](https://github.com/youarebritish) nearly single-handedly reversed the route file format, which deserves a great deal of praise. SOC would not be able to handle route files without his work.
* **Quest Category**: Categories are only used for selecting which sideops will appear in an Area of Operations. The user can choose whichever category that they feel will fit the sideop best.
  * The sideop does not need to match the category perfectly (ex: using ELIMINATE_HEAVY_INFANTRY for a sideop that involves assassinating a VIP, or using ELIMINATE_PUPPETS for a sideop that involves rescuing zombies).
* **Quest Rank**: this is essentially the GMP reward for completing the mission. The user can choose any rank between 300,000 GMP (S rank) and 30,000 GMP (I rank), as they please.
* **Quest Title**: This is the sideop's name that shows up on the iDroid in-game.
  * The title itself is aesthetic. The flavor text has no affect on the gameplay.
* **Quest Description**: Like with the Quest Title, the Quest Description will appear on the iDroid menu in-game, when you select the sideop on the side-missions list.
  * The description is likewise flavor text, with no bearing on the gameplay.
* **Progress Notification**: This determines the notification text which pops up when the player completes a task for the sideop (ex: Prisoner Extracted \[1/3]).
    * Users can create Custom Notifications by clicking on the 'Custom...' button. For information on creating a Custom Notification, read '[Custom Notifications Guide](https://github.com/Morbidslinky/SOC#custom-notifications-guide)'.

* **Locational Data textboxes**: These textboxes will read sets of coordinates (x, y, z and y-axis rotation) and create a 'box' on the Details Page for the specified coordinate.
  * Read '[SOC QuickMenu Guide](https://github.com/Morbidslinky/SOC#soc-quickmenu-guide)' for how to get in-game coordinates.
  * The user does not need to fill out every Locational Data textbox, only the textboxes for the objects they wish to use in the sideop.
  * **There is no enforced limit on how many coordinate sets can be used in a sideop, although the user should still consider the game limitations when setting coordinates (ex: only 3 heavy vehicles can be reliably spawned into a quest). Additionally, the extra resources used in sideops can strain the game's allocation and cause crashes (ex: spawning 40 prisoners in a sideop). Certain Infinite Heaven features, such as helicopters and walker gears in free roam, may already be using additional resources. As such, a player may encounter game crashes if they have such features enabled when they enter a quest area. The user should be considerate of these limitations when creating their custom sideops.**
  * While the textboxes prompt the user to input {pos={X, Y, Z},rotY=Y-Axis Rotation,}, SOC will accept any 4 numbers as a coordinate set (ex: {pos={1, 2, 3},rotY=4,} and 1 2 3 4 are both valid inputs). If there are less than 4 numbers in a set, the coordinate is auto-filled with 0.00 as the remaining numbers.

### Once the user has filled out the required Setup information, and input their desired Locational Data, they can click the "Next >>" button in the bottom-right corner to build the Details Page and continue to [Step 2](https://github.com/morbidslinky/SOC/wiki/Step-2:-Details). The user can return to the Setup Page at any time, without losing any changes.
