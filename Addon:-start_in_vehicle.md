## Description
This addon handles starting players in a vehicle through the editor while handling join in progress, the addon's feature can also be used at any point through out the mission. We will go over its functionality, and how it is utilized.

## How To Setup (Script)
Run the following function locally on the machine of the unit that should be affected:
```sqf
/*
Arguments:
    0. <String> Type of event to publish.

    1. <Any> Parameters to pass to the event handlers.

        1.0. <Object> Unit to be added to the queue.

        1.1. <Array>
            1.1.0. <String> Variable of the vehicle that the unit will be moved into.
    
            1.1.1. <Array> or <Boolean> Position of the location the player will be teleported to incase it was not possible to move him into the vehicle or if the value is boolean then the player will not be teleported anywhere in that case.
    
            1.1.2. <Boolean> Use cargo seats.

            1.1.3. <Boolean> Use turret seats.
    
            1.1.4. <Boolean> Use commander seat.
    
            1.1.5. <Boolean> Use gunner seats.
    
            1.1.6. <Boolean> Use driver seat.
*/

[
    "AET_start_in_vehicle_EH_request",
    [
        player,
        [
            "AET_HELI_1",
            [0,0,0],
            true,
            true,
            true,
            true,
            false
        ]
    ]
] call CBA_fnc_serverEvent;
```