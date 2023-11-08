# Guide to creating a simplified vehicle model

## Prerequisites

Basic knowledge of beamNG vehicle modding is necessary. Theoretically all you need is a text editor, but VS code and blender 3.6 with the new [jbeam addon](https://github.com/BeamNG/Blender-JBeam-Editor/releases/tag/v0.1.4) for it makes things much easier. Alternatively, use the text editor and jbeam tool of your choice.

Personally, i use Github Desktop to make updating to this repo easy, but file managment on your PC is up to you.

You can start with either the original beamNG simple_traffic files of the covet, or grab the files from [bastion for rwd](https://github.com/O1LER/Simplified-vehicles-for-beamMP/tree/33d8b7bf143e64dc2a94a936dae0a4246ccb0165/vehicles/bastion/simple_traffic) or [wendover for fwd](https://github.com/O1LER/Simplified-vehicles-for-beamMP/tree/e3419dfee757e0c95cdeed7a9a9b8b660a06b706/vehicles/wendover/simple_traffic)

I recommend using bastion or wendover from this repo, since they are already trimmed down to the minimal parts necessary.

I will use `vehicle` as a placeholder for the vehicle name

## File preparation

Put the copied files into a new folder, following the common scheme for beamNG, then further into a simple_traffic folder

`vehicles/vehicle/simple_traffic` for example

Rename the files with the name of your car. Open them all, batch rename `wendover` to `vehicle` for example, over all four files.

Feel free to also batch-rename the author field with your own name, exhcanging O1LER with your own. To give credit where its due, i left synsol in there.

##  simple_vehicle.jbeam

First file we are going to adjust. Skip over the engine and transmission.

First part we are going to touch is the main part

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/e0d5c13e-db57-4e56-9feb-6ea3c7f225f2)

Notice that its marked `isAuxiliary`. This means, in order to see the part in the ingame part selector, you need to activate the `Show auxiliary content` box later on.

Open up blender, import the vehicle.dae

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/942760d6-1e58-4f02-b261-753a32e1beaa)

then the simple_vehicle.jbeam. Import only the main part, simple_traffic_vehicle

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/d221bbca-63e7-48dc-b5be-a1842fcc0ea1)

At the moment, the blender jbeam tool seems to only be able to export one jbeam object at a time, so to play it save, im also only loading one at a time

