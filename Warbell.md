The map is built off of a decompile. All models are added back, however light entities are not restored.

Tons of custom terrain shaders were added without `q3map_tcMod scale` key like the originals had. This is because the decompilation process already works with the scaled version of the shaders (`q3map_tcMod` is a compile-time directive), so the terrain already had the original scaling baked-in.

The repository contains lowercased versions of several textures in the map for Radiant compatibility on case-sensitive operating systems. The game does not care about case sensitivity so these don't need to be included for any variations made from this source, this is purely for editor purposes.

Terrain alphamod brush paths are changed to point to the shaders included in this repository. The original map used `textures/wb_alphamod/...` path, but because this is a compile-time shader, it was never included with the original map, so it would have to be recreated anyway. Thus for convenience, I've changed the paths and included them here.

The truck models have `_remap` key for windows for compile-time remapping (original map does this via mapscript).

Texture alignment on the rock models deviates slightly from the original, due to `q3map_tcMod scale` resulting in slightly different projection in BP format compared to AP.

<img alt="rocks" src="https://github.com/user-attachments/assets/4f06c034-85e5-4c40-892e-3384c825175e" />

&nbsp;

Obvious texturing errors near the bridge on the first stage and on the cliffs next to guardhouse have been fixed.

<img alt="riverbed_cliff" src="https://github.com/user-attachments/assets/d0fc96d2-f6c9-4d56-98d7-55fd31aeaa10" />
<img alt="guardhouse_cliff" src="https://github.com/user-attachments/assets/db316841-7e16-4e17-8806-4d890b73faff" />

