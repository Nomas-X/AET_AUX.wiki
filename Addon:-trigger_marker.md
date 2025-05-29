## Description
This addon handles the visualization of mission triggers by marking them with area and point markers. We will go over its functionality, and how it is utilized.

## How It Works
When a player joins the mission, they gain access to two diary buttons (if they meet the visibility criteria) that allow them to show or remove local trigger markers. These markers are created and updated based on the trigger zones already placed in the mission.

Trigger zones are scanned and visualized by the addon using two types of markers per trigger:

An area marker, showing the size and shape of the trigger zone.

A point marker, showing the exact center of the trigger and optionally its name.

Who can see and use this functionality is controlled by the addon setting `Mark Triggers For`. Only players that match the selected option will be able to access and use the feature. The below picture shows how the markers appear in-game once activated:

![Trigger Marker](https://github.com/user-attachments/assets/6d5896b9-b73c-4003-89d0-da2464c7d1ae)

## Addon Options
In the below picture you can see the list of addon options that this addon provides:

![Addon Options](https://github.com/user-attachments/assets/a8209d14-dd2d-46f1-b176-af23efc10667)

* **Allow Trigger Marker For:** Only marks the triggers if the user is in the specified group.
  * **Admin:** Only the admin will be able to use the mark action.
  * **Zeus & Admin:** Only the admin and Zeus will be able to use the mark action.
  * **Everyone:** Everyone will be able to use the mark action.

## Additional
If you want to grant a specific unit to be able to use the trigger marker action without relying on rank the addon option setting you can assign it a flag using the following code:
```sqf
player setVariable ["AET_trigger_marker_alwaysAllowed", true, true];
```