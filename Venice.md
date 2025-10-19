The map is built off of a decompile. All models are added back, however light entities are not restored.

I've recreated a lot of the ASE model prefabs used in this map, by extracting surfaces out of the BSP, and exporting the models out of Blender. The models are obviously included here, but I have also included the Blender project files in the repository (found in the [venice/extras](https://github.com/Aciz/et-map-source-rebuilds/tree/master/venice/extras) directory) as well as the scripts I used the export the models.

Most lamps in the map use incorrect models and render completely black in-game. These have been fixed in this version to use models with shaders that work with `misc_model` entities (please excuse the lack of lighting in the rebuild).

<img alt="lamps" src="https://github.com/user-attachments/assets/6e5cacdf-2691-407e-aa1e-1dd830937aaa" />

&nbsp;

An incorrectly textured door at the cafe near allied spawn has been fixed - the door was opening from the handle side in the original map.

<img alt="cafe_door" src="https://github.com/user-attachments/assets/704565ac-729f-4736-92b2-fef07670f7a4" />

&nbsp;

The truck near the boat end position has corrected shaders applied to the windows via `_remap` key.

<img alt="truck" src="https://github.com/user-attachments/assets/c3b786a6-8b71-4cf2-9c2f-87c4a396d7bf" />

&nbsp;

The fog in the canal uses a custom shader which sets the fog direction explicitly. Modern compilers have a slightly different algorithm for determining the implicit fog direction, and it was producing bad results here. Explicitly setting the fog direction via `q3map_fogDir` also improves the fog rendering at the boat barrier #2 area, over the original.

<img alt="canal_fog" src="https://github.com/user-attachments/assets/5c33627e-cc28-423a-bcc4-dd3526d7107b" />