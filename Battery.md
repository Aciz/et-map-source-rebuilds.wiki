The terrain in original Battery is very messed up, with lots of blending errors. However, compiling the map source using the PCX images released along with the source files fixes most of these. Because of this, the blending setup in Battery matches the map source release, rather than the original map. The changes are very minor overall, and you probably won't even notice the difference unless you know where to look. In the future I might take back the original blending setup and fix the errors in it, but for now, this is a slightly deviated setup from the original. We can only guess, but likely either one of these happened during Battery's development: SD wanted to work on it more and had changed the PCX map after compiling the release already, but ran out of time, shipped an ealier version and later released the WIP version's PCX map, or they accidentally compiled the release version with an outdated (or updated) PCX map, and didn't notice.

Terrain blending has been converted from PCX alphamap to use `q3map_alphaMod` instead. The map source release still has some broken blends, and I've fixed few of these in this version.

* West beach 3-way blend, next to the boat
<img alt="west_beach" src="https://github.com/user-attachments/assets/e7f81664-8ae2-4034-b68d-9ff3381d9889" />

&nbsp;

* East beach, between the boat and rock
<img alt="east_beach" src="https://github.com/user-attachments/assets/24a29b80-bee0-4d7a-8ae1-d2dbb41ebf77" />

&nbsp;

* Above west bunker (completely redid this, the original was so messed up)
<img alt="west_bunker_hill" src="https://github.com/user-attachments/assets/74d44b9e-8b03-482f-b2e2-a19936faa178" />

&nbsp;

The leak near Axis 2nd spawn is fixed on this version. This spot leaks in the original map source, because the shader applied on the surface turns the brush into a detail brush.

<img alt="leak_axis_2nd" src="https://github.com/user-attachments/assets/c7758f1b-0d59-4f36-8c1b-bdf31425e197" />

&nbsp;

The dragon teeth models at the beach have had their model paths fixed to point to the path matching the ET mapping SDK release (`models/mapobjects/miltary_trim/dragon_teeth.md3` -> `models/mapobjects/military_trim/dragon_teeth.md3`).

<img alt="model_path" src="https://github.com/user-attachments/assets/42dae45d-d796-40f8-b496-bf21890a5a22" />

&nbsp;

The truck at the backdoor has a fixed shader applied to it's windows via `_remap` key, so they render correctly as a `misc_model` entity.

<img alt="backdoor_truck" src="https://github.com/user-attachments/assets/0104c5e3-ac76-4a78-b9af-8c8456ec70c3" />
