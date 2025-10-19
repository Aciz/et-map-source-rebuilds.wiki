The map is built off of a decompile. All models are added back, however light entities are not restored. The terrain blending (originally done via PCX alphamap) is redone using `q3map_alphaMod` brushes.

The road going through the map has been made into a `func_group` entity with `_cs 0` key. The original map was compiled without `-patchshadows` (obvious since the pipes near Allied 1st spawn don't cast any shadows), so when the map is compiled with it, the road would cast ugly shadows underneath it.

An obvious texturing error near the MG42, overlooking the middle part of the map, has been fixed on this version.

<img alt="mg_terrain" src="https://github.com/user-attachments/assets/7198e8ef-115f-4124-8144-ffb7e59be826" />
