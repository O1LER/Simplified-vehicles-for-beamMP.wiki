Contains all suspension elements

~~Simple_traffic cars are setup a bit differently than their more realistic counterparts. In the main body there are directly the wheels as a subpart. Inside the wheels lives the suspension. I can only assume, but i guess the simple_traffic cars started their life with only wheels, no suspension, so it was added later as a subpart of the wheels. Strange, but works~~

## Hold on with that, going to change the part tree around, to what it actually should be

For us, this means that by moving the wheels in the `simple_vehicle.jbeam` in a previous step, the suspension should already line up pretty good

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/c93cd354-8bef-48cc-b8e2-f137c8703466)

You can check the alignment with the meshes visually and adjust if necessary. This is found in `simple_vehicle_wheels.jbeam`, adjust the `nodeOffset`

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/e30b7dff-4936-4dba-a457-0ac384b47a7d)

Adjust the strut values for `beamSpring` and `beamDamp` if necessary, according to the vehicle weight

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/d0e52020-7044-4230-b683-b4809624fd60)

[Next Page](https://github.com/O1LER/Simplified-vehicles-for-beamMP/wiki/simple_vehicle_wheels.jbeam)