Terrain blending has been converted from PCX alphamap to use `q3map_alphaMod` instead.

Oasis terrain contains few broken terrain blends. These are unfixable due to trying to achieve 3-way texture blending, without changing the shaders around. I have corrected one of them, on the hills above the old city wall.

<img alt="oldcity_hill-3way" src="https://github.com/user-attachments/assets/670df55b-3d2a-44b4-be23-0d5cd592ee8b" />

&nbsp;

Other spots with 3-way blends (not fixed)
  * Hills right of cave entrance on Allies 1st spawn.
  * Indoor area at the door next to old city wall.

The dragon teeth models around the broken tank have had their model paths fixed to point to the path matching the ET mapping SDK release (`models/mapobjects/miltary_trim/dragon_teeth.md3` -> `models/mapobjects/military_trim/dragon_teeth.md3`)

<img alt="model_path" src="https://github.com/user-attachments/assets/a1eb286d-449f-4560-9477-2d6037423adb" />
