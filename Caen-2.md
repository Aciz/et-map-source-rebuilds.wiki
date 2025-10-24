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

Some metal shaders in the original map very clearly use nonsolid metal shaders incorrectly. Some of these were never nonsolid in the original map, due to old compilers not accurately deducing contentparms for a brush when using mixed contentparms on different faces, but a lot of them still were. These have all been corrected. Additionally, few brushes which used a non-shader variant of a metal texture (thus producing no metal sounds), but clearly should be metal, are changed to use a proper metal shader.

The brushes highlighted in the images below are all nonsolid in the original map, but have been corrected to be solid on this version (yes, you can in fact shoot through the gate side on the original map).

<img alt="nonsolid_metal_1" src="https://github.com/user-attachments/assets/3bc4d999-2eaf-4e86-b514-7331066adfd1" />
<img alt="nonsolid_metal_2" src="https://github.com/user-attachments/assets/9b9a8c9d-a8a8-4b4d-880e-9451f48a133c" />
<img alt="nonsolid_metal_3" src="https://github.com/user-attachments/assets/d14ef48b-68ee-4acd-8a0c-aabad62db7f9" />
<img alt="nonsolid_metal_4" src="https://github.com/user-attachments/assets/68d45d7e-1c2b-4fdb-a5ad-471e0393ed16" />
<img alt="nonsolid_metal_5" src="https://github.com/user-attachments/assets/b87a5781-94ec-4464-9c3c-f62721a300a4" />
<img alt="nonsolid_metal_6" src="https://github.com/user-attachments/assets/ae663e40-f0d6-426e-ba31-7e38461fba3f" />






