Contains the wheels

Maybe the most annoying part, finding the correct mesh name for the rims, tires and hubcaps.

Inside the `common` vehicle in the beamNG files, you can find folders with wheels, tires and hubcaps

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/7b0b6323-4740-4af0-aeb5-c485b4008365)

So far i ended up opening the .pc file of the standard config i used as a guideline, to figure out the actual internal names of these parts

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/db94e586-7355-4807-b9aa-4e5b9faa5b2d)

Then its a question of opening tire jbeams, and searching for that internal name. Once found, copy the mesh name

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/738792be-6d1f-4809-b3f2-be509d091b81)

Notice that the `scale` of the mesh might need adjusting, reference the jbeam where you just found the mesh name and copy over the scaling

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/a08fe930-e094-4e13-abc9-b65efb45328d)

Same steps for wheels and hubcaps. So far i only needed to adjust the scaling of tires, nothing else.

Should the wheel/hubcap need position adjusting

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/d5d875f3-07e0-4798-8f7e-174ddcadc685)

Adjust their `baseTranslation`
![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/802b6e54-37be-4b69-935f-67f5c2ddc15a)

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/df57689d-7258-47a6-979e-410e1465face)

Adjust the `hubRadius` and `hubWidth` (maybe also `wheelOffset`) of the node/beam wheel in the `pressureWheel` section

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/a2f19bd6-c847-4d9e-b9ff-844d0cd522a3)

So that it fits the used tire

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/8120b1b4-c685-454c-b0a6-6e3ef0698d1d)

You should now have something that resembles the original car, but with less nodes/beams

![image](https://github.com/O1LER/Simplified-vehicles-for-beamMP/assets/44237025/800c6b30-be81-46d8-a3c0-054a1d09b1ce)

Feel free to polish the work by adding a steering wheel or different bumpers/wheels.
For me this is usable and good enough as a first version. Additional parts can always be added later

Upload the four files to this github repo (in the branch of the car you worked on) and pick the next :-P

Thanks and greetings, O1LER