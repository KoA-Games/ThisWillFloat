# This Will Float

A Unity survival-game prototype I've been working on at KoA Games. The idea
is to build a raft, load it, and see whether it stays afloat. Where you put the
weight should matter as much as how much you carry.

The repo has two main threads of work: the raft prototype in C#, and a volcanic
island environment built with Blender and Python.

![Blender render of the volcanic island and vegetation](https://github.com/KoA-Games/ThisWillFloat/raw/87039cc/This%20will%20float%20DEMO/Blender/Volcano/ColorZoneTransitionRefinement_R70_Renders/02_three_quarter_overview.png)

*An R70 Blender development render used to check vegetation placement. This is
the environment work, rather than a screenshot of the raft simulation in Unity.*

## The raft

I split the raft into sections so loading one side could change its balance.
Each section has several buoyancy points. They sample the wave surface and
apply lift and damping at their positions, giving the raft both movement and
rotation.

Cargo changes the section's mass and center of mass. The connectors compare
the sections' weight and relative motion, build up damage, and can break after
a warning period. There are also controlled failure sequences for trying out
how overload, tipping, and sinking should look. Some of that timing is scripted
for the demo.

The core files are [`BuoyancyBody.cs`](Assets/_Project/Scripts/Prototype/BuoyancyBody.cs),
[`RaftSection.cs`](Assets/_Project/Scripts/Prototype/RaftSection.cs), and
[`SectionConnector.cs`](Assets/_Project/Scripts/Prototype/SectionConnector.cs).
[`FailurePrototypeController.cs`](Assets/_Project/Scripts/Prototype/FailurePrototypeController.cs)
sets up balanced, overweight, and unbalanced loading scenarios.

## The island

The island work grew into a set of tools for placing vegetation and moving the
scene from Blender to Unity. I used surface height, slope, and material zones
to decide where plants could go, then checked the generated placement separately.

In the R70 pass, I kept the existing 1,668 placements and added 430 around the
transition areas. The export report records 2,098 placements using 166 reusable
meshes. The verifier checks the previous layout's fingerprint, the volcano
mesh, and whether the new plants float above the ground, sit too far below it,
or land in the wrong zone.

The Unity import rebuilds the scene from exported meshes and metadata. Blender
procedural shaders don't transfer directly, so the materials need a separate
Unity setup.

That work lives on the [`agent/r70-unity-migration` branch](https://github.com/KoA-Games/ThisWillFloat/tree/agent/r70-unity-migration).
The [implementation notes](docs/engineering-case-study.md) link to the placement
scripts, verifier, import builder, and recorded results.

## Opening the project

The project files record Unity **6000.5.1f1**. The raft prototype is under
[`Assets/_Project/Scripts/Prototype/`](Assets/_Project/Scripts/Prototype/).
The separate [`This will float DEMO/`](This%20will%20float%20DEMO/) folder holds
the island scene experiments and editor tools. These are different work areas
in the same repo.

It's still a prototype. I haven't measured a controlled performance comparison
for the dense vegetation scene yet.

Water, sky, plants, rocks, and props include third-party packages. My work here
is the raft code, project tools, placement scripts, and integration. See the
[asset notes](docs/third-party-scope.md) for the package names and code locations.

[Joelis Jung](https://github.com/JoJoJung1011) · [KoA Games](https://github.com/KoA-Games)
