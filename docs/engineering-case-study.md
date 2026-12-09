# Raft and island implementation notes

## Raft balance and failure

The raft prototype uses an analytic wave surface and Unity rigidbodies.
[`WaveSurface`](../Assets/_Project/Scripts/Prototype/WaveSurface.cs) combines
three sine waves for height and estimates the normal from nearby samples.
[`BuoyancyBody`](../Assets/_Project/Scripts/Prototype/BuoyancyBody.cs) samples
that surface at several points, then applies lift and damping at each point.
It also tracks submersion, flooding, and loss of buoyancy.

[`RaftSection`](../Assets/_Project/Scripts/Prototype/RaftSection.cs) accumulates
cargo mass and moment. It calculates the center of mass from the structure and
its cargo, with limits on how far the center can move for gameplay stability.

[`SectionConnector`](../Assets/_Project/Scripts/Prototype/SectionConnector.cs)
uses mass difference, relative angle, linear velocity, and angular velocity to
estimate stress. Warning time and damage accumulate before it breaks.
Reinforcement changes the strength and warning timing.

The demo also has deliberately controlled behavior.
[`FailurePrototypeController`](../Assets/_Project/Scripts/Prototype/FailurePrototypeController.cs)
can gradually reduce buoyancy in the overweight preset, add tipping torque for
an uneven load, and trigger flooding after a warning. `SectionConnector` has a
separate scripted failure path. These make failure sequences easier to tune;
they aren't a claim that every visible motion emerges from the buoyancy model.

## Placing the island vegetation

The Blender tools sample the volcano's surface and use height, normal, slope,
and material zones to choose placement areas. Stable seeds make it possible
to repeat a layout while adjusting the rules.

R70 adds plants around gaps and transitions while preserving the R69 layout.
The recorded export contains 2,098 placements from 166 unique vegetation meshes.
Of those placements, 1,668 were preserved and 430 were added in R70.

The separate verifier compares the volcano mesh hash and material slots,
checks the previous placement fingerprint, and tests the new plants against
their surface zones and grounding tolerances. Its recorded result reports no
floating, buried, or zone-mismatched additions in that pass. These are bounded
checks on the added objects, not a guarantee about every surface in the scene.

The record also includes five 1600×900 renders for reviewing the layout. Code
can check counts and placement constraints; the renders are still needed to
judge how the scene looks.

The following links point to the inspected R70 revision so the scripts and
reports stay together:

- [Placement refinement script](https://github.com/KoA-Games/ThisWillFloat/blob/87039cc/This%20will%20float%20DEMO/Blender/Volcano/refine_color_zone_transitions_r70.py)
- [Independent verifier](https://github.com/KoA-Games/ThisWillFloat/blob/87039cc/This%20will%20float%20DEMO/Blender/Volcano/verify_color_zone_transitions_r70.py)
- [Verification result](https://github.com/KoA-Games/ThisWillFloat/blob/87039cc/This%20will%20float%20DEMO/Blender/Volcano/ColorZoneTransitionRefinement_R70_Renders/color_zone_transition_refinement_r70_verification.json)
- [Unity export report](https://github.com/KoA-Games/ThisWillFloat/blob/87039cc/This%20will%20float%20DEMO/Assets/_Project/R70VolcanoMigration/Source/Reports/R70_UnityMigrationExportReport.json)
- [Unity import builder](https://github.com/KoA-Games/ThisWillFloat/blob/87039cc/This%20will%20float%20DEMO/Assets/_Project/R70VolcanoMigration/Editor/R70VolcanoMigrationBuilder.cs)

## Moving the scene into Unity

The export carries mesh data, transforms, vertex colors, UVs, normals, camera,
lighting, and material metadata. The Unity builder reconstructs the scene and
its materials from that data.

The export report explicitly marks Blender procedural shaders as not preserved.
The Unity side uses URP materials and exported colors/textures instead. The
Blender render in the README shows the source placement being reviewed, not a
verified visual match between the two engines.

I haven't published a controlled GPU performance comparison. The placement
counts describe the content generated, not a measured rendering speedup.
