The map is built off of a decompile. All models are added back, however light entities are not restored. The terrain blending (originally done via PCX alphamap) is redone using `q3map_alphaMod` brushes. Note that this map uses some models from RTCW, which are not included in the repository. However, these are (unnecessarily) included in the original `et_beach.pk3`, therefore I have opted to not host them here.

The original ET Beach has a vertex lit terrain. I have setup a lightmapped terrain for this version.

The skybox had a singular brush which was using `skies/sd_wurzburgsky`, while the rest of the sky has `skies/sd_goldrush`. This caused the map to have two skyboxes emitting light. I have swapped the brush with `skies/sd_wurzburgsky` to also use `skies/sd_goldrush`, so the map is only lit by one skybox.

The skybox of the map has been raised slightly. The terrain in the map goes slightly inside the skybox brushes, which caused really ugly shadows on those places now that the terrain is lightmapped. Clip brushes have been placed to the height where the original skybox was, to keep the playable area the same.

Invisible sides of the sea water brush have been textured with `common/nodrawwater`.

The "bottom" of the map (big brush sealing the map) was originally textured, and unnecessarily lightmapped. I have caulked this as it's invisible in normal gameplay anyway.

The three breakable barricades on the beach are consistently shootable and breakable with bullets on this version. This means they also block bullets. The original ET Beach had an inconsistent behavior on these, presumably due to older compilers inconsistently deducing brush contents when using mixed contentparms on brush sides. While they don't really make sense to be shootable by bullets, most of the brushes in them are shootable and block bullets in the original, so I opted to make them be consistent to that due to it being the majority behavior.

The terrain in original ET Beach has some texture alignment issues, presumably originating from the porting job from RTCW to ET. I have fixed these, however a side effect of this is that the terrain texturing is aligned slightly differently in some places, which you will notice in the screenshots on this page. Below is an example of the misaligned textures, near the Sea Wall.

<img alt="texture_align" src="https://github.com/user-attachments/assets/dab6d405-b788-485a-baad-a271c7580688" />

&nbsp;

The terrain has few brushes textures with `common/terrain`, which are invisible in game. I have textured these.

<img alt="terrain_holes_1" src="https://github.com/user-attachments/assets/fc3f7a25-d55d-4fcf-8008-b82ecff54aba" />
<img alt="terrain_holes_2" src="https://github.com/user-attachments/assets/86b1db38-4fcb-462f-a5ff-4fc81eba8fda" />

&nbsp;

Similarly to the holes in the terrain, the seabed had large brushes that were textured with `common/terrain` and not visible in game. I have added these to the terrain, and textured them.

<img alt="beach_underwater" src="https://github.com/user-attachments/assets/58cef5fd-4769-4e1e-b0e5-7c0f24f90184" />


