First file we are going to adjust, contains engine, transmission and the main body. Skip over the engine and transmission.

First part we are going to touch is the main part

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/e0d5c13e-db57-4e56-9feb-6ea3c7f225f2)

Notice that its marked `isAuxiliary`. This means, in order to see the part in the ingame part selector, you need to activate the `Show auxiliary content` box later on in beamNG.

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/15738a73-2fbc-4f6e-ba5c-cc5a8c0a32e0)

Open up blender, import the vehicle.dae

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/942760d6-1e58-4f02-b261-753a32e1beaa)

then the simple_vehicle.jbeam. Import only the main part, simple_traffic_vehicle

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/d221bbca-63e7-48dc-b5be-a1842fcc0ea1)

At the moment, the blender jbeam tool seems to only be able to export one jbeam object at a time, so to play it save, im also only loading one at a time

Adjust the position of the nodes so that they resemble the new bodyshape. Try to select the same nodes on the left and right side of the car together, to ensure that they stay parallel to eachother. For distance adjustments in left/right, i use the scale tool, since this guarantees that both nodes on the left and right side will stay an equal distance away from the centerline

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/61a1a940-94ce-4537-96c9-b0a9950487bb)

Select the jbeam object in the scene tree and export it back to the simple_vehicle.jbeam

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/3fafc154-e569-47d5-9f60-a0695f883e89)
![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/e99e159b-6ff0-4bc7-8765-4d30bfe52e3e)

Keep blender open, open/reload the jbeam file in the text editor. Exchange the names of the meshes in the `flexbody` section, referencing the mesh names in blender.
If theres multiple options, choose the most standard one. I used a standard variant as a guideline, for example this bland wendover

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/b99a5faa-3d10-47d2-83ab-a31ef3af9b8a)

Personally, i delete every mesh that does not fit the appearance of the standard vehicle in blender, so that i should end up with only the basic option of a part, instead of three different ones. Less clutter and confusion, but you do you.

Many mesh names might already line up, since beamNG is somewhat consistent with naming between vehicles

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/14be2025-b5e4-4695-93ff-adf71fc27dcb)

The meshes are loosely visually grouped into sections, body, engine, dashboard, doors...

Notice that for the glass and lights, you need to change the name just under `deformGroup`
![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/fe303857-56e0-4125-b991-474fbab92d43)

Load the car in beamNG, and it may look something like this

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/0ffe1924-b735-4f53-8263-cf619cb28516)

Check the beamNG console the see which mesh failed to load, and correct/check their names in the jbeam

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/dcb42be9-2094-46d4-bebe-a608b6d30a4a)

Once you got all (most) of the parts that are attached to the body itself, we can move on to adjust the suspension positions.
Locate the suspension in the `slots` section and adjust the nodeOffset on z axis for back/forth and x axis for up/down
![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/e6be9874-675f-414a-8dcd-d0e616a6d7e5)

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/ac839659-b838-4e65-a169-4cf971bbff59)


Adjust the position of the light sources

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/995a2b00-056c-4266-893a-ec97b849b537)

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/51115000-8577-4fa7-ade1-e5c3f303aff1)

`baseTranslation` z axis for back/forth and x axis for up/down

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/ef727f84-e57a-483d-8803-99906ff14d7e)

[Next page](https://github.com/O1LER/Simplified-vehicles-for-beamMP/wiki/simple_vehicle_parts.jbeam)