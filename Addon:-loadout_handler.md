## Description
This addon handles all players' loadouts on join or respawn. We will go over its functionality, and how it is utilized.

## How It Works
When a player joins the server the addon's event handlers will be added to him. The notifications are done based on the set up of the CBA settings while  the server logs all incidents regardless. Logging does include vehicle inflicted damage. Additionally AI units can be tracked to be able to tell who damaged a certain friendly AI unit. The below picture shows how the notification will look like based on if you are the instigator, the victim or an admin: 

When a player joins the server or respawns their loadout will be adjusted based on the addon's CBA settings. The addon can be split into 2 parts:

### Basic Equipment Handling
The basic equipment part handles the items in the following slots:
* Radio
* Watch
* Binoculars
* Map
* GPS
* Compass

If there is an item already present in a slot, then the addon will not replace it unless it is a radio that is not TFAR compatible. This way the basic equipment portion acts as a fail safe while still allowing the mission maker to set things in the editor.
### Inventory Handling
The inventory part handles items that will be added to the player's uniform. If a player's uniform does not have enough space for the items that will be added then the size of the uniform will be increased to allow the addition of all items specified in the CBA settings. The change to the uniform's container size only applies to the uniform the player is wearing, meaning selecting the same uniform in an arsenal will undo the size increase.

## Addon Options
In the below picture you can see the list of addon options that this addon provides:

![Addon Options 1](https://github.com/user-attachments/assets/ba42b848-2855-4f3d-adf6-9de630bb7639)

![Addon Options 2](https://github.com/user-attachments/assets/ab054131-edbd-4c4d-9e7f-fb98f737da01)

* **Enable Loadout Handler:** Controls if the loadout handler addon is enabled.
* **Enable On Respawn:** Controls if the loadout handler runs on respawn.
* **Basic Equipment**
  * **TFAR Compatible Radios List:** Contains the list of TFAR compatible radios that will not be replaced by the script if found on the player.
  * **Radios In Need Of Programmer:** Contains the list of radios that need a MicroDAGR Radio Programmer to set frequencies.
  * **Radios For Everyone:** Controls if all players should have radios.
  * **Radio Programmers If Needed:** Controls if a MicroDAGR Radio Programmer will be added if the radio needs it.
  * **Radio Class Name:** The class name of the radio that will be given to the player if they have no valid radio item.
  * **Hand Watches For Everyone:** Controls if all players should have watches.
  * **Hand Watch Class Name:** The class name of the watch item that will be given to the player if they have no watch item.
  * **Binoculars For Everyone:** Controls if all players should have binoculars.
  * **Binocular Class Name:** The class name of the binoculars item that will be given to the player if they have no binoculars item.
  * **Maps For Everyone:** Controls if all players should have maps.
  * **Map Class Name:** The class name of the map item that will be given to the player if they have no map item.
  * **GPSs For Everyone:** Controls if all players should have GPSs.
  * **GPS Class Name:** The class name of the GPS item that will be given to the player if they have no GPS item.
  * **Compasses For Everyone:** Controls if all players should have compasses.
  * **Compass Class Name:** The class name of the compass item that will be given to the player if they have no compass item.
* **Inventory Handling**
  * **Uniform Equipment To Add:** Contains an array of the items that will be added to the player's uniform inventory.