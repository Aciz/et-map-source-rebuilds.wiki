The map is built off of a decompile. All models are added back, however light entities are not restored. The terrain blending (originally done via PCX alphamap) is redone using `q3map_alphaMod` brushes.

Some faces of the river brushes have been re-textured with `common/nodrawwater` instead of the river shader (these were never really visible in regular gameplay anyway).

All `misc_gamemodel` entities using `models/mapobjects/light/sconce3.md3` have been swapped to use `models/mapobjects/light/sconce3.mdc`. The game ships with `sconce.mdc` file rather than `sconce.md3`, however the model loading code will try loading `.mdc` if `.md3` isn't found, and vice versa. Therefore models work fine in the original map, they are just changed here so that they display correctly in Radiant.

<img alt="model_path" src="https://github.com/user-attachments/assets/bb6c5660-f824-45c9-8b02-23d2fff4dd6d" />

&nbsp;

Some obvious texturing errors in the walls of the MG42 room with the team door have been fixed (please excuse the lack of lighting on the rebuild).

<img alt="mg_walls_1" src="https://github.com/user-attachments/assets/6eccccb7-300c-442f-8937-124b3412d0fe" />
<img alt="mg_walls_2" src="https://github.com/user-attachments/assets/b462f9dc-7ca8-4ae4-8855-ae1a94097220" />

&nbsp;

The misaligned texturing on the doc house walls has been corrected.

<img alt="docs_wall" src="https://github.com/user-attachments/assets/62980ba4-e5b2-4a97-bb0b-9b77788daf3a" />

&nbsp;