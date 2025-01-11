## Description
This addon handles the on join disclaimer and weapon safety. We will go over its functionality, and how it is utilized.

## How It Works
When a player joins the server he will be checked to determine if he has already seen the disclaimer for this mission. If he has not seen the disclaimer then the disclaimer and weapon safety function will run. If the player has already seen the disclaimer then he will not see it again for the duration of this mission. The weapon safety is enabled once the player joins unless the addon option for it is set to no safety. The safety removal can be done by multiple different ways including by a custom disclaimer or intro. The below picture shows how the disclaimer looks to the player:

![Disclaimer](https://github.com/user-attachments/assets/b02d6d71-005a-4530-ac2e-a6b0bafffa7d)

## Addon Options
In the below picture you can see the list of addon options that this addon provides:

![Addon Options](https://github.com/user-attachments/assets/a93874dd-7353-40c1-9849-2d78cd2e4fc5)

* **Enable Disclaimer:** Controls if the disclaimer is shown.
* **Enable Sponsor Logo:** Controls if the sponsor logo is shown during the disclaimer.
* **Disable In Editor Preview:** Controls if the disclaimer is shown in the editor preview.
* **Disable Weapon safety Based On:** Controls the mode the safety is handled with if any:
  * **No Safety:** Weapon safety will not be turned on.
  * **Disclaimer End:** Weapon safety will be turned on until the disclaimer ends.
  * **Time:** Weapon safety will be turned on until the chosen amount of time has passed since the safety was turned on.
  * **Distance:** Weapon safety will be turned on until the player has made it as far as the chosen distance from his spawn location.
* **Time Based Safety Removal:** Sets the needed time to pass before safety is removed automatically if mode is set to Time.
* **Distance Based Safety Removal (In Meters):** Sets the needed distance the player must be away from his spawn point before safety is removed automatically if mode is set to Distance.

## Custom Disclaimer / Intro
To run a custom disclaimer or intro after the standard disclaimer run the following script in `initPlayerLocal.sqf`:

## Custom Safety Removal