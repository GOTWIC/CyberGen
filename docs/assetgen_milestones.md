# Stage 2 milestone log (assetgen)

The full record of every stage 2 milestone, for the sessions that build and validate them. The
root [README](../README.md) has the short version. Spec: [`assetgen_scope.md`](assetgen_scope.md)
(what each milestone adds and when it is done: section 14). Each milestone's entry grows here
as it lands, as in [`citygen_milestones.md`](citygen_milestones.md).

## Milestones

| Milestone | What it adds | Status | Outputs |
|---|---|---|---|
| AG0 | Contract and spike: package `assetgen/`, asset spec and skill, a brief and hash per building, glTF writer, triangulator, assetgen's part of the Unreal exporter; three generated buildings in Unreal 5.8 to measure Nanite size, import time and Lumen cost | Done | [`docs/progress/AG0`](progress/AG0) |
| AG1 | Building shells: genomes, the facade grammar with six facade systems, walls with window openings, slabs, parapets, proxies; `assetgen build` keeps unchanged assets; Blender previews; the contribution for the first assets in Unreal | Done | [`docs/progress/AG1`](progress/AG1) |
| AG2 | Facades: windows, balconies, fins and panels as parts instanced within a building, every facade system, massing articulation, wear by grime and wealth, thumbnail uniqueness and budgets per building class | Done | [`docs/progress/AG2`](progress/AG2) |
| AG3 | Street fronts: a shopfront per unit by use, doors, lobbies, docks, garages, awnings, sign boxes, mounts, party and blind walls; walkable doorways in Unreal | Done | [`docs/progress/AG3`](progress/AG3) |
| AG4 | Roofs and connections: roof forms and finishes, roof equipment for every roof item, helipads, green roofs, facade details, skybridges with landing doors, sky tube portals and stations | Done | [`docs/progress/AG4`](progress/AG4) |
| AG5 | Types, landmarks and slopes: per-type generators, complex families, hero landmarks, buildings on M13's slopes, the art-direction loop | Done | [`docs/progress/AG5`](progress/AG5) |
| AG6 | Materials and textures: the shared library per era, trim sheets, decals, window interiors, signage atlases, per-building parameters; textured master materials in Unreal | Done | [`docs/progress/AG6`](progress/AG6) |
| AG7 | Street elements: roads with markings, sidewalks, bridges, viaducts, interchanges, tunnels, quays, transit structures, megasite elements | Done | [`docs/progress/AG7`](progress/AG7) |
| AG8 | Props, plants and signs: prop variants per district style, trees by species, neon signs, billboards, holo-ads | Done | [`docs/progress/AG8`](progress/AG8) |
| AG9 | Scale and release: every sample modelled, `assetgen sweep`, the Windows check, `assetgen lock`, HLOD and Lumen settings at city scale | Planned | |
| AG10 | Layered districts: M14's slabs per tile with soffits, fascias, rails, lights and colonnades, their columns, stairs and elevators; the deck's streets on the slab and solid ramps; undercity roofs meeting the soffit; `asset_decks` and `street_decks` | Done | [`docs/progress/AG10`](progress/AG10) |
| AG11 | Interiors for M11's places | Planned (not scheduled yet) | |
| AG12 | Water: per body and tile a surface (LOD chains carrying the current, a foam mask and the sea's wave weight) and a bed at M16's depth with the banks' slopes under the water; banks by kind with riprap stones; AG7's walls and piers into the bed; water textures and catalog; `M_CgWater` (Single Layer Water, waves) and underwater volumes | Done | [`docs/progress/AG12`](progress/AG12) |
| AG13 | Ground cover and grass: every piece of M16's open land textured by its cover kind and blended by its wear, shade, edges and moisture; grass and small plants as instanced clumps per tile (decision 13.9 (a)), swaying in Unreal and fading out at 60 to 100 m; `ground_grass_clear` and the budgets | Done | [`docs/progress/AG13`](progress/AG13) |
| AG14 | Fit and finish, from the first run-through: junctions meeting their roads at M18's heights, smooth curved walls, roof equipment seated on its roofs, M19's frames, piers and masts, embankments, bridges drawn once, nothing over a lane under 4.6 m; the fit checks `asset_grounded` and `asset_clash` (`assetgen fit`) | Done | [`docs/progress/AG14`](progress/AG14) |
| AG15 | Cyberpunk facades and night, from the first run-through: seven new facade systems, window patterns and skins past the grid, two or three finishes a building, the neighbor rule (towers within 150 m never alike by day or night); every building lit its own way by use and hour, crown and edge light, logos; spot lamps, light pools and sign washes in Unreal | Done | [`docs/progress/AG15`](progress/AG15) |
| Sky tube fixes | Fixes between milestones (issues #94, #97): sky tubes on plain pylons drawn as before M19 (masts an option), ribs at citygen's rings along the whole line, an LED band in the line's color on each lit one (neon, brighter by night) | Done | [`docs/progress/sky_tubes`](progress/sky_tubes) |
| AG16 | Performance (scope 14.17, issue #96): a benchmark in a standalone game process, frame time, VRAM, RAM and import targets for Delta on the Windows PC, structural fixes from what it shows, budgets in the build; upscaling measured, DLSS later | Planned | |
| AG17 | Road surfaces by construction (scope 14.18), with stage 1's M22: AG7's road, junction, sidewalk, median and corner pieces meshed from M22's pavement map, their boundaries the map's stored vertices never split, interiors by constrained triangulation, barriers along stored edges, decals on the face that holds them; a `street_watertight` check (every interior map edge in exactly two pieces at the same positions); AG14's step and strip checks reading 0 | Done | [`docs/progress/AG17`](progress/AG17) |
| AG18 | Hero vehicles (scope 14.19): hand-designed cars, trucks and hover vehicles as Blender scripts on a shared kit, seven made-up brands, one multi-view sheet a car; not a generator; game packs (LODs, baked textures, collision) for 18 of them, parked in the generated cities (step H) | In progress | [`docs/progress/AG18`](progress/AG18) |

## AG0: contract and spike

**Built.** Package `assetgen/` (CLI `python -m assetgen`, tests in `tests/assetgen/`):
- the asset spec with era presets for the ten eras (`spec.py`, `presets.py`; `assetgen spec
  validate|schema`), the `assetgen` skill (prompt to asset spec, no API call) and a sample,
  `cities/vesper_bay/asset_spec.json`;
- `assetgen brief BUILD` (`brief.py`): `assets/briefs.json`, one brief and sha256 per
  building in its own frame: its record, masses and floor grid, every mass edge split into
  facade regions classed by what they face (front, street, alley, canal, plaza, park,
  courtyard, atrium, party, blind, open, upper, hidden), neighbors within 3 m, skybridges,
  portals, sign slots, mounted props, facade plants, green roofs, POIs, lot, property,
  district style, M13's `base_m` and `plinth_m` where present, and the spec's sections for
  it; `preview_edges.png`; the brief schema (`assetgen brief schema`); `assetgen brief diff`;
- the exact integer triangulator with holes (`triangulate.py`), the mesh builder on integer
  millimeters (`mesh.py`) and the deterministic glTF writer (`gltf.py`, with
  `KHR_mesh_quantization` and `EXT_mesh_gpu_instancing` as options);
- the determinism harness: goldens for the small test city, seven Vesper Bay buildings, the five
  samples' briefs, two spike buildings and a triangulation, Mac = x86 (`citygen-x86`);
- the spike (`spike.py`): a 975k-triangle tower, a shopfront row, a shanty stack and a test
  tree, with assetgen's entries for the Unreal exporter (`unreal_contribution.json`), shown in
  Blender (`assetgen/blender/spike_preview.py`) and imported into a throwaway Unreal 5.8
  project (`assetgen/ue/spike_import.py`, `spike_shots.py`, `unreal_spike.py`).

**Briefs of the samples** (M10 code): every building of the seven sample builds has a
brief (2,460 to 6,686 per city, 7 to 22 s each); M10's eight district regenerations change
only briefs of their district and seam (none unexplained; seam 0 to 32 buildings).

**Measured** (scope section 11 has the numbers): Nanite costs about 70 bytes per source
triangle cooked as the spike writes meshes, 46 without UV1 and vertex colors (the scope
assumed 14); 23 to 72 s of Nanite build per million triangles on the shared Mac; distance
fields and Lumen cards 2 to 4 MB and 4 to 15 s per mesh whatever its size; Interchange reads
`KHR_mesh_quantization` (source files only, 24% smaller) and not `EXT_mesh_gpu_instancing`;
simple collision boxes per mass work by `UBX_` mesh names and from Python; Custom Primitive
Data per component works; 5.8 has Nanite foliage (voxel shape preservation, settable from
Python) and experimental Nanite Assemblies (built in 1.7 s for 14,738 parts, but cooked to
125 MB).

**Decisions:** section 13's recommendations taken as provisional answers (2026-10-27, until
Swagnik overrides), set as the asset spec's defaults.

**For later milestones:** AG1 welds vertices on a face plane and keeps UV1 and vertex colors
only where needed (glass, signs); COLOR_0 is a base-color multiplier in glTF (grime as a
gray; per-window ids in alpha); parts come from the manifest as hierarchical instanced
meshes, not glTF instancing or assemblies; distance fields and Lumen cards stay off for
buildings (hardware ray-traced Lumen on the PC); AG8 tries voxel Nanite foliage for trees;
the exporter work AG0 could not do (M15 not on main) is listed in `unreal_export.md`; asks of
citygen (scope 4.5) gained the facade props M6 hangs where no wall spans their height
(Vesper Bay: 1,419 AC units, 573 signs, 484 awnings off a wall).

## AG1: building shells

**Built.** The building line's first generators (`assetgen/buildings/`) and the build:
- **genome** (`genome.py`): district palette (era preset with the spec over it, district
  additions, a landmark's palette), property family (a complex's buildings share discrete
  genes and colors, step continuous ones), building genes per mass group (`base`, `body`,
  `top`: system, window type, rhythm, bay, window share, sill, head, reveal, corner pier,
  cornice, parapet, bands) and per building (ground band, crown, corner, finish, base strip,
  colors, wear, dirt height), all blake2b of ids, quantized; `effective` gives the genes a
  shell used;
- **facade systems** (`systems.py`): unitized curtain wall, punched concrete, precast panel,
  punched brick, corrugated, shanty patchwork; every other system falls back to the nearest
  (`FALLBACK`), types with a fixed system (`TYPE_SYSTEM`), roles to mass groups, material
  slots with their tint channel, the 23 CPD floats;
- **grammar and shell** (`shell.py`, `meshbuf.py`, `rings.py`): floor rows per mass (ground,
  louver, lantern, parking rows), bays between corner piers at real corners, openings by
  window type and region class, storefronts per unit, mount panels; walls welded per plane
  with zipper strips, reveal pockets and panes, caps (`triangulate(..., keep_straight=True)`),
  ring strips for parapets, cornices and bands (mitered, beveled past 1.5 offsets), roof
  equipment blocks; spiked rings and pinched courts cleaned; every part closed; on M13's
  slopes the pivot at the building's `base_m` and a plinth under every mass on the base,
  down into the lowest ground under the footprint (`shell.plinth_mm`; AG5 steps it);
- **proxies** (`proxy.py`, at most 500 triangles) and **collision** (`collision.py`: convex
  pieces per mass, boxes where rectangles);
- **`assetgen build`** (`assetgen/build.py`, `manifest.py`, `asset_checks.py`,
  `contribution.py`, `buildings/envelope.py`): briefs kept when their inputs are, asset hash
  per building, 256 m tile packs made in up to 4 worker processes where hashes changed,
  manifest, report, `unreal_contribution.buildings.json`, files written only when their
  bytes change; checks `asset_coverage`, `asset_envelope`, `asset_meshes`, `asset_unique`,
  `asset_budget`; then AG7's street stage (`--no-streets` skips it; its report written only
  when another of its files changed, so an unchanged rebuild writes no file), one verdict
  for both;
- **`assetgen preview`** (`previews.py`, `blender/preview_assets.py`): the city from proxies
  (and with every shell), districts and the blockout's street cameras at full detail,
  contact sheets per type and one of 64 buildings across the city, on the blockout's
  city.blend without its building boxes;
- tests `tests/assetgen/test_ag_shell.py`, `test_ag_build.py`; goldens under `ag1` (the small
  city's manifest and asset files, nine Vesper Bay shells as GLB).

**Samples** (all five checks pass in each; 4 workers on the shared Mac):

| City | Buildings | Shell triangles | Of section 11's estimate | Packs | Build |
|---|---|---|---|---|---|
| Vesper Bay | 5,793 | 21.8 M | 0.59 | 1.29 GB | 50 to 119 s |
| Saltreach Free Port | 3,135 | 15.4 M | 0.76 | 0.91 GB | 46 s |
| Delta Megacity | 5,417 | 24.0 M | 0.65 | 1.41 GB | 75 s |
| Nexus City | 6,519 | 21.5 M | 0.59 | 1.27 GB | 71 s |
| Greyhook | 2,671 | 11.4 M | 0.49 | 0.67 GB | 26 s |
| Vesper Bay Pinned | 6,658 | 20.6 M | 0.54 | 1.22 GB | 62 s |
| Vesper Bay Stacks | 6,686 | 20.1 M | 0.55 | 1.19 GB | 63 s |
| Cragmouth | 6,800 | 22.7 M | 0.57 | 1.33 GB | 74 s (3 workers), streets 7 s more |

About 58 bytes of glTF per shell triangle (positions, normals and UV0 everywhere; UV1 and
colors on glass only); proxies 7 to 498 triangles (median 23 to 40). A second build writes
no file (3 to 14 s). Uniqueness: nearest pair outside a family 4.4 to 6.1 apart (k = 4).
Cragmouth (M13, merged after AG1's first builds): 4,359 plinths.

**Mac = x86** (run before the validation rule deferred it to `docs/determinism_check.md`):
whole-city builds of Vesper Bay and Greyhook byte-identical in `citygen-x86` (279 and 171
files); AG1's tests passed there, the small city's goldens included.

**Exporter**: M15 was not on main, so only the contribution file
(`unreal_contribution.buildings.json`); `unreal_export.md` ("From AG1") lists the exporter
work. After M15 merged, a PR of its own did it: `citygen unreal` layers every
`assets/unreal_contribution.*.json` over the blockout, each shell an actor at its pivot in
place of its blockout box, with stage 2's masters reading the tints from Custom Primitive
Data (saved as the components' defaults) and convex hull collision; the contribution's
`asset` became the shell node's Interchange name (`<key>_shell`) and the patch slots spell
out their tint rule (the small city's `testport_files` golden moved with them). Greyhook
and Cragmouth imported, imported again and checked (`docs/progress/AG1/unreal/`).

**For later milestones**: AG2 gets about 40% of section 11's triangle estimate for parts
(reveals are in the shells for now), the other facade systems (`systems.FALLBACK`), massing
articulation, wear and the thumbnail hash; AG3 storefront detail and doors (mount panels
already keep mounts off the glass); AG4 roof equipment (blocks now), skybridge landings and
portals; AG5 per-type and landmark generators; AG6 reads the slots, tints, UVs and CPD
layout as the material contract; citygen: footprints with zero-width spikes, self-crossing
rings and pinched courts (`rings.tidy` cleans them).

## AG2: facades

**Built.** Facade parts, the remaining facade systems, massing articulation, irregularity,
the thumbnail half of the uniqueness check and budgets per building class
(`assetgen/buildings/`):
- **parts** (`parts.py`): windows (frame by style, sill, lintel), mullion and transom caps,
  spandrel panels, balconies (rail, solid, enclosed, glass), louver panels, fins and crown
  fins, sunshade blades, shutters, grilles, boards, infills, screen blades, egg crates and
  add-on boxes, structural members (columns, beams, diagonals cut level at their nodes),
  capsule pods, window AC units, dishes, arcade columns, balconettes, podium canopies, masts
  and spires. Each is made in its own frame from quantized parameters (whole centimeters,
  5 degree steps), named `part.<type>.<style>.h<hash>` by its parameters (the `h` keeps
  Blender from reading a trailing number as a copy suffix), and closed (the mesh check runs
  on every part mesh). Within a building a part placed 8 times or more is instanced
  (`INSTANCE_MIN`), else merged into the shell by slot (unless turning it to its facade and
  rounding to the millimeter would fold a triangle: `survives`);
- **systems** (`systems.py`): the thirteen remaining facade systems of 5.1.2 (spandrel
  ribbon, fin wall, diagrid, exoskeleton, board-marked concrete, stucco with shutters,
  timber infill, tiled eaves, standing seam, louvered industrial, capsule stack, the
  perforated clean-tech skin, hangar cladding), so `FALLBACK` is empty and every era
  draws its own systems; floor ranges per system (`FLOORS`, with a stand-in outside them),
  frames, sills, balconies and the system's feature per entry; industrial systems a roof
  palette of their own (galvanized and coated metal, white membrane, tar) and a dado (a
  block or concrete base band 1.2 to 3.6 m high) on their ground walls;
- **genome** (`genome.py`, `GENOME_VERSION` 2): per group frame, sills, balcony type and
  pattern (residential and hotel uses only), the system's feature genes and part sizes; per
  building corner cut, setback, canopy, arcade and their sizes by the era's weights
  (`systems.ARTICULATION`), the dado, and `irreg`, quantized from grime, the district's
  wealth and a building's own rate; `effective` keeps every gene a shell used (part
  families, articulation, crown, irregularity);
- **articulation** (`articulate.py`): chamfered and rounded corners (convex, 60 to 120
  degrees, between free facades, on every mass with a vertex there), setback ledges on
  towers of 14 floors and more, stepped and halo crowns, masts and spires, arcades with
  the floors above cantilevered over them, podium canopies over the ground floor, the
  mechanical louver bands of AG1;
- **grammar** (`shell.py`): punched window widths from the genome's bay snapped to 5 cm,
  so frames repeat across facades; door rows and balconies only where the facade has room
  over a sidewalk, lot or park (`Facade.room`), once per bay; ribbons for spandrel ribbon
  walls; caps, fins, members and timber on the bay lines; eaves and ribs as strips;
  irregularity (boards, infills, replaced frames, AC units, grilles, dishes, add-on boxes,
  shutters left open) by `irreg`; pockets at a convex corner keep clear of it;
- **envelope** (`envelope.py`): parts by reach (flush up to 0.16 m out, strips as AG1's,
  deep up to 1.81 m out at 3 m and higher; masts and spires within `mast_cap` over the
  highest roof), instanced parts by the corners of their boxes;
- **thumbnails** (`thumb.py`): each building drawn as the contact sheet frames it, 64 px,
  by a small z-buffered rasterizer (shell triangles and the boxes of parts that stand out),
  shaded by slot tint; over 16 x 16 blocks a difference hash (480 bits: the drawing's
  structure) and each block's mean shade in four steps (1,024 bits: its tone);
- **checks** (`asset_checks.py`): `asset_unique` also asks every pair of buildings outside
  a family to differ by 8 bits of their thumbnails (a building filling under 10% of its
  thumbnail, a long thin shed, is told apart by its genes alone); `asset_budget` per class
  (low, mid, high, tower, mega by height and type): unique triangles at most k times section
  11's estimate for the building's bays and roof plus a base, instances at most i per bay
  plus a base, and the city's part meshes within 40% of its shell estimate;
  `asset_meshes` covers the part packs;
- **build** (`build.py`, `GEN_VERSION` ag2.7): a part pack per tile, `parts/<tile>.glb`,
  one root node per part mesh; the building record's `parts`, `instances`,
  `part_triangles`, `thumb`, `thumb_fill` and `class`; the report's parts line and
  instances by part;
- **previews** (`previews.py`, `blender/preview_assets.py`): parts as one geometry-node
  instancer per pack picking each point's mesh from the pack's collection, with their
  building's tints (`--no-parts` leaves them out; a node group per part mesh and the glTF
  importer's per-mesh deletions made a whole city quadratic to load, so the importer's
  temporary objects now go in one batch), proxies only where a view needs them, whole
  cities at 16 samples, towers of each era (`--views towers`), contact sheets with every
  building's parts;
- **exporter** (`contribution.py`): each building entry's `parts` (kind, type, glb, node,
  asset, count, triangles, xforms, building) and `instances` (`unreal_export.md`, "From
  AG2");
- tests `tests/assetgen/test_ag_facades.py` (new), `test_ag_shell.py`, `test_ag_build.py`;
  goldens regenerated (below).

**Samples** (every check passes in each; 4 workers on the shared Mac):

| City | Buildings | Shell triangles | Part meshes (triangles) | Part instances | Merged | Unique triangles (of budget) | Drawn | Nearest thumbnails (bits) | Packs (shells + parts) | Build |
|---|---|---|---|---|---|---|---|---|---|---|
| Vesper Bay | 5,793 | 26.2 M | 13,875 (0.8 M) | 1.3 M | 131,282 | 27.0 M (0.53) | 88.0 M | 24 | 1.54 GB + 67 MB | 396 s |
| Saltreach Free Port | 3,135 | 16.0 M | 9,068 (0.5 M) | 0.9 M | 65,477 | 16.5 M (0.58) | 58.0 M | 20 | 0.94 GB + 41 MB | 43 s |
| Delta Megacity | 5,417 | 27.2 M | 13,366 (0.7 M) | 1.3 M | 125,209 | 27.9 M (0.54) | 84.9 M | 21 | 1.59 GB + 57 MB | 93 s |
| Nexus City | 6,519 | 26.4 M | 14,443 (0.8 M) | 1.1 M | 145,183 | 27.2 M (0.53) | 79.9 M | 13 | 1.55 GB + 63 MB | 155 s |
| Greyhook | 2,671 | 13.9 M | 10,244 (0.6 M) | 0.8 M | 62,490 | 14.5 M (0.45) | 53.3 M | 30 | 0.82 GB + 49 MB | 57 s |
| Vesper Bay Pinned | 6,658 | 26.5 M | 14,673 (0.9 M) | 1.2 M | 152,488 | 27.3 M (0.51) | 83.7 M | 25 | 1.56 GB + 72 MB | 88 s |
| Vesper Bay Stacks | 6,686 | 25.8 M | 14,421 (0.8 M) | 1.1 M | 151,018 | 26.6 M (0.52) | 79.8 M | 17 | 1.52 GB + 70 MB | 96 s |
| Cragmouth | 6,777 | 27.3 M | 13,165 (0.7 M) | 1.0 M | 159,127 | 28.0 M (0.52) | 73.9 M | 30 | 1.60 GB + 60 MB | 88 s |
| Vesper Bay Decks (checks only) | 5,856 | 25.8 M | 13,834 (0.8 M) | 1.2 M | 132,424 | 26.6 M (0.51) | 84.1 M | 16 | 1.51 GB + 66 MB | 102 s |

Build: the building stage of `assetgen build` with 4 workers on the M4 Pro, shared
with other sessions' Unreal, Blender and test runs while these ran (load 10 to 50):
43 to 155 s, Vesper Bay's 396 s under the heaviest load.

**Goldens**: written again on the Mac (`tests/assetgen/goldens.py --builds`): AG2 changes
every shell (punched widths, articulation, dado, merged parts) and adds the part packs, so
the small city's manifest and files and the nine Vesper Bay buildings move; the briefs, the
spike and the triangulation do not.

**Found in the sample builds**: plain industrial sheds of one size drew the same thumbnail
in Nexus City and Delta Megacity (3 to 7 bits apart; their metal walls and dark roofs left
nothing for 4 px blocks to tell apart), hence the dado and the industrial roofs; then
sheds whose roofs differed only in tone (a white membrane and galvanized metal, tar and
dark grey) were still 5 to 7 bits apart, since a difference hash keeps only the signs of
gradients, hence the tone bits (23 to 70 bits after); three long warehouses in Delta filling 5 to 8% of their thumbnails, hence the
sliver line at 10% (under 0.4% of any city's buildings); a bay with paired windows placed
its balcony twice (now once per bay, `test_no_part_is_placed_twice`); diagrid pockets at a
convex corner met (now kept a reveal plus 6 cm from it); a terraced tower over 100 m on
Vesper Bay Decks with paired windows (two openings a bay, about 56 shell triangles a bay)
came to 1.03 of the tower class's budget at $k = 1.8$, hence $k = 2.0$ for towers, as for
high and mega buildings.

**Exporter**: no code change; the parts are in the contribution in the format of
`unreal_export.md` ("From AG2"), and the exporter's stage 2 import (merged while AG2 was
built) takes them: `tests/test_unreal.py::test_stage2_takes_assetgen_parts` (every listed
part an instanced actor `<key>.<kind>` with the entry's pivot, Custom Primitive Data and
transforms, its mesh a node of the tile's part pack, AG2's slots as materials); Vesper
Bay's manifest has 14,280 instanced actors for its buildings' parts, all 1,306,362
instances of its contribution. Unreal check: the coordinating session's call.

**For later milestones**: AG3 storefronts, doors, lobbies and docks (the ground band is
still AG1's storefront glass and door gaps; the arcade and canopy leave room for them); AG4
roof equipment (blocks), shed roof forms, skybridge landings and portals; AG5 per-type
generators (shanty and industrial sheds share the generic grammar; the thumbnail check's
slivers are long sheds), landmarks and stepped plinths on slopes; AG6 materials per slot
(the slots and tints are the contract; parts carry their building's CPD); the determinism
check (Mac = x86) waits for `docs/determinism_check.md`.

## AG3: street fronts

**Built.** The ground band of every building (`assetgen/buildings/fronts.py`, the part kit's
street-front families in `frontparts.py`):
- **band** (`band_top`): every prism mass on the ground (for a building on an M14 deck, on
  the deck's top: `shell.ground_mm`) has a band from its foot to its first floor line (the
  whole mass when less than 1 m is left above, at most 7.5 m), built apart from the rest of
  the shell as the building's second mesh (`<id>.front`, layer 1 of the mesh buffer,
  `meshbuf.split`). Per zone (the industrial dado or the base strip, then
  the wall) the wall is one polygon with the openings as holes, or as notches where they
  reach the pavement (`_pieces`: every zone line meets the openings of the zone beside it,
  so no T-junction); each opening a pocket (head, jambs split at the zone line, sill unless
  it is a notch, the pane at the back); the cap under the mass notched at every notch, the
  cap at the top the interface with the shell above, so both meshes are closed. Upper
  regions over a party region are fire walls (`firewall`, no windows). A pocket keeps off
  the corners (`_clear`), off other edges of the mass (`_blocked`) and off the recesses
  already cut down to the pavement on the other facades (`_meets`: two recesses either side
  of an acute corner);
- **shopfronts**: one per ground-floor unit by its use (food, bar, club, arcade, cyberware,
  clinic, pawn, convenience, laundromat and the rest): frame by the genome's front genes
  (aluminum, painted, steel, timber), riser (tile, stone, dark, paint, wall), a recess of
  0.25 to 0.45 m by use, transom, mullions, a door at the unit's entrance (glass, panel, barred, revolving),
  shutters (box, half down, down) and grilles by grime and wealth, counters for food,
  frosted glass for clinics, posters, a light box, screens for arcades, a dark club front
  with its canopy and a rope queue, neon on the fascia; the fascia plate over the opening is
  where AG8's sign box and awning hang (the opening's head stops under a mount);
- **doors**: a door at every entrance the units do not take: main (one or two leaves of the
  genome's style in a recess 0.45 to 0.9 m deep, steps up inside it, a canopy over it where
  the facade has room and no podium canopy), service, loading dock (opening 1.2 m up, steel
  lip, bumpers, seal) or roll-up door, garage mouth (height bar, barrier arm, half-raised
  grille), yard gate. A door that cannot be cut where the model has it shifts up to 1.2 m
  along the facade, then into the corner piers (a short facade), else hangs flush on the
  wall (always on a band too low for a door: a platform, a dock's plinth); a main
  entrance between two units keeps room for its own door (the shopfronts stop short: a
  lobby between the shops); a unit or entrance the model put on a wall a neighbor stands
  against, or on a facade too short for it, goes to the nearest facade of its mass with room
  and not into a court (`Band.rehome`, in place of the ground windows there) else flush on
  the nearest band facade, open walls first (`leftovers`), marked `moved`. Each door's record: id (`<building>.door.e<k>` or
  `.u<k>`), kind, entrance or unit, use, walkway, position, outward normal, size, depth,
  steps, flush, moved, class;
- **mounts**: AG1's panels wherever a mount would fall on glass now also cover awnings;
  plates behind wall lights and cable ends, trellises under facade greenery, scaffold ties on
  the piers behind scaffolding (`hardware`); downpipes on blind and fire walls and murals on
  fire walls of 5 x 5 m and more (`walls`);
- **decals** (`_decals`, cells of AG6's decal atlas, at most 14 a building): grime along the
  foot of the wall, leaks under the band's windows, rust beside metal doors, graffiti on
  blank stretches by grime and the district's danger (more on alleys, blind and fire walls),
  posters and stickers on the piers between shopfronts, cracks and moss on blind walls by
  wear and greenery. A tile's decals are one mesh of quads 1 cm off the walls in its pack
  (`decals.<tile>`, a primitive per cell, UV0 0 to 1 over each quad): mesh decals in
  Unreal, alpha quads in Blender;
- **genome** (`GENOME_VERSION` 3): front frame, riser, door style, steps, fascia and paint,
  recess depth and shutter share, drawn under purposes of their own (`front.*`), so every
  earlier gene keeps its draw; `effective` adds the front genes a building used;
- **collision** (`collision.py`): a ground mass's hulls start at the band's top; the front
  collides as drawn in Unreal (complex collision);
- **checks** (`asset_checks.py`): `asset_access` (a door at every entrance and unit, each
  open to its walkway: a step out of the doorway, 1 m, else 3 or 6 m past a corner of its
  own that juts beside it, then straight to the walkway's nearest point with no building in
  between; the model's walkway when it reaches it, else the ground walkway in front of the
  door, written into the record for stage 4; a door facing a neighbor or with no walkway
  within 15 m ahead (a road without a sidewalk on its side, open ground, a canal) is
  reported, not failed: the model put the entrance there) and
  `asset_mounts` (every sign slot, mounted prop and facade plant on a panel or pier, never
  on glass, `fronts.mount_check`; one on a stretch of its edge the shells tidy away, a spike
  of the lot's ring (all of the edge or all but a stub of it, `ShellBuilder.kept`), or over
  or under every wall of its edge, a shop sign over a low building under an M14 deck, is
  reported apart); on a deck city the access check's paths are blocked only by
  buildings of the door's own level; `asset_budget` counts 1,500 triangles per ground-floor
  unit and per street front on top of section 11's estimate;
- **build** (`build.py`, `GEN_VERSION` ag3.5; since the fast import's merge, m18.3: a shell
  with no triangles, its front the building's whole height, has a node with no mesh and the
  record's `node` null, the front's contribution entry replacing the building's blockout
  actor, so the packs hold no empty mesh, AG10's Unreal check's open item): the
  front node beside the shell in the tile pack, the decal mesh per tile, the record's `front` (node, triangles, slots, `band_m`),
  `doors`, `checks.mounts`, `checks.doors`, `level` on a deck, and the stats' units and
  decals; materials: every AG3 slot in AG6's catalog (doors, steps, steel, rubber, roll-up
  doors, stanchions, fascias, mounts, trellises, pipes, risers, lit faces, neon and screens,
  paints, posters, graffiti, murals; a bar's dark glazing its own interior row), decal slots
  `decal.<cell>` on the `decal` master with the cell's index;
- **previews** (`materials/preview.py`, `blender/ag6_preview.py`): AG6's textured previews
  now draw the fronts and decals with the shells, AG2's instanced parts (one geometry-node
  instancer per pack, the building's tints on each instance, the materials reading them from
  the instance), beside the props, plants and signs AG8 on AG6 draws;
- **exporter**: below;
- tests `tests/assetgen/test_ag_fronts.py` (new), `test_ag_facades.py` (the part kit has
  AG3's families; the band's top cap is a `structure` face), `tests/test_unreal.py`.

**Samples** (every check passes in each; 4 workers on the shared Mac):

| City | Buildings | Front triangles (shell) | Doors | Shop / main / service / dock / garage / gate | Flush | Moved | Facing a neighbor / nothing ahead | Mounts | Decals | Tile packs | Build |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Greyhook | 2,671 | 4.2 M (12.4 M) | 10,388 | 8,570 / 1,376 / 348 / 61 / 21 / 12 | 200 (1.9%) | 279 | 109 / 2 | 9,479 | 10,827 | 1.04 GB | 58 s |
| Cragmouth | 6,777 | 8.0 M (24.8 M) | 25,331 | 21,094 / 2,491 / 1,670 / 57 / 6 / 13 | 1,062 (4.2%) | 1,700 | 496 / 26 | 29,832 | 22,576 | 2.06 GB | 156 s |
| Vesper Bay Decks (checks only) | 5,856 | 7.3 M (23.9 M) | 22,710 | 18,989 / 2,335 / 1,280 / 82 / 11 / 13 | 992 (4.4%) | 1,510 | 466 / 12 | 26,654 | 20,341 | 1.95 GB | 130 s |

Front triangles are the street fronts' own (the shell's in brackets, without them); doors by
kind; flush doors hang on the wall (no recess fits, or the band is too low); moved doors
left a wall a neighbor stands against or a facade too short; "facing a neighbor / nothing
ahead" are the access check's reported doors (the model put the entrance there); mounts are
sign slots, wall props and facade plants checked against the band's openings. Build: the
building stage of `assetgen build` (tiles and checks), with other sessions' Unreal and
Blender runs on the machine.

**Goldens**: written again on the Mac (`tests/assetgen/goldens.py --sections ag1 ag6
vesper`, the new `vesper` section rewriting the Vesper Bay buildings alone): AG3 changes
every shell (the band cut out, its own node), adds the decal meshes to the tile packs and
the fronts and decals to the buildings' contribution, so the small city's manifest, files
and materials files and the Vesper Bay buildings move; the briefs, the spike, the
triangulation, the library pixels, the street and prop goldens do not. Written again
(`--sections ag1 ag6`) after merging AG8 on AG6 from main: the small city's files and
materials move again (AG8's textured props and the `ag6.2` library in the contributions),
its manifest is AG3's.

**Found in the sample builds**:
- M3 puts ground-floor units on walls a neighbor stands against: a shopfront row in the
  small test city had four of its six units on party walls. Their doors now move to the
  nearest open facade.
- Main entrances fall between two units, or just outside one, on facades the shops fill;
  hence the lobby room kept between the shopfronts.
- Short facades left no room inside their corner piers; hence doors into the piers.
- Shop signs hang 2 m up over narrow units; hence door heads stop under a mount.
- The access check's first straight path clipped a building's own corner where it juts out
  beside a door (Cragmouth); hence steps 3 and 6 m out.
- Some Cragmouth streets have no sidewalk on the building's side, so the only walkways
  "ahead" were across the block; hence "ahead" means within 15 m.
- On Vesper Bay Decks:
  - buildings under the slab blocked the paths of doors on it; hence buildings of the
    door's own level only;
  - shop signs at 5 to 6 m hang over 3.5 m undercity buildings, and street signs fall
    under buildings standing on the deck; these are reported apart;
  - a temple platform (1.5 m) and a loading-dock plinth (1.2 m) took a door taller than
    their band, which opened the band's top; hence no cut door in a band under 1.65 m.
- A lot ring with a 5 m spike carried a facade plant (Cragmouth); reported apart.
- Scaffolds stand 0.8 m off their walls, so none got ties until the filter allowed 1.5 m.
- Two sessions on different branches rewrite the shared texture library cache in turn
  (`~/.cache/cybergen/assetgen_library`, a few minutes each time); builds here used a
  folder of their own (`ASSETGEN_LIBRARY`).

**Exporter**: as `unreal_export.md` ("From AG3: street fronts, doors and decals"):
`citygen/unreal.py` (`fallback_full` in the mesh record and its hash, an entry's own `ids`
and `level` on its actor, door tags, `doors_of` and the `doors` flat graph) and
`citygen/ue/import_city.py` (the Nanite fallback at every triangle, `cg.door=` tags);
`tests/test_unreal.py::test_stage2_takes_assetgen_fronts`. Unreal check: with AG4's
(`docs/progress/AG4/unreal/`): fronts flush with their shells, doorways walkable into the
recess to the door, the hull from the band line, every door tagged and in the doors data
asset, decals on the walls; a one-floor building its front takes whole has an empty shell
node, which the exporter now leaves out (its entry's `triangles` counts the front's).

**Open.** Shell vertex colors for grime and edge wear are not written (the masters draw grime
from the ground by the building's dirt height, CPD, and read no vertex colors; COLOR_0 on
every slot and both masters would change), and frames, sills and seals map their sets by
UV0 in meters, not trim-sheet strips (a master path without the per-building UV offset is
needed): AG9, or a follow-up of AG6. Awnings stay AG8's props (their posts collide as AG8's
props do). Doors the city puts against a neighbor or before a road without a sidewalk are
reported, for the city to change. On a slope a building's front stands at its base (the
main entrance's ground), so on the downhill side its shopfronts sit over the blank plinth
down to the lowest ground, and AG8's awnings there hang on the plinth: AG5 steps the
plinths and the band with them. Buildings on a deck have their fronts on the slab (AG10
does the rest). Mac = x86 waits for the deferred determinism check.

## AG4: roofs and connections

**Built.** What stands on and between the buildings, in the shell builder's passes
(`assetgen/buildings/roofs.py`, `connections.py`, `details.py`, the part kit's AG4 families
in `roofparts.py`) and a stage of its own for the skybridges (`assetgen/skybridges.py`):
- **roof forms** (`roofs.plan`, before the masses are built; `build_form`): a pitched roof
  stands in the building's top floor (its attic: the mass's walls stop a floor lower), or
  for a one-floor shed in the top of its tall floor, so it never rises over the model's
  mass. Hip and gable (a rectangular top, the era's gable share), pagoda (curled corners),
  mansard (any other top, or where roof items need a flat top) by the crowns `pitched` and
  `pagoda_roof` up to 12 floors; sheds, warehouses, hangars and yards by their own gene
  (`roof_form`: sawtooth with north glazing, gable, barrel, flat); the aerospace crown
  `dome` a barrel vault. A ridge that would rise past the attic is flattened to fit, down to
  8 degrees (`FLATTEST`); a shed's own form needs a rectangle, else its roof stays flat; a
  window row that then starts on the street front's top keeps a 0.1 m sill strip.
  Eaves by the era (under 0.6 m) only on edges nothing stands against; a one-floor storey
  on another mass is all roof. AC units, tanks and antennas on a slope stand on steel
  dunnage down to it;
- **finishes and copings**: every flat roof open to the sky in its era's surface with a
  gravel field, a paver terrace or a membrane with a walkway (gene `roof_finish`); a metal
  or stone coping on every parapet (gene `coping`);
- **green roofs**: M3's green areas on the building as a planted bed 0.5 m in on its soil,
  a gravel border and a paver path through the larger ones (`green_roofs`, canonical
  geometry from citygen's `geom`, so a court touching the edge never breaks the mesh);
- **roof items** (`items`): an asset for every one: AC units (four styles), water tanks
  (timber, steel, panel), antennas (whip, dish, lattice), helipads and AV pads with their
  markings and edge lights, mechanical penthouses with exhaust stacks (merged, in the
  building's wall tint); billboards stay
  AG8's signs. An item under a corridor (a guideway or skybridge over the roof) is made
  lower: a shorter antenna, a squat panel tank, a penthouse without stacks
  (`roof_items_lowered`). Access huts on roofs of three floors or more, vents and skylights
  by roof area, the empty billboard frame crown of the neon era where no billboard stands,
  each only where `envelope.fits` (a skylight straddling a notch of the roof is moved);
- **parts** (`roofparts.py`): roof equipment (`ROOF`) is always instanced
  (`parts.INSTANCE_ALWAYS`, even once in a building), on slots that take no tint, so the
  exporter gathers it per tile; penthouses and billboard frames merge into the shell. Every
  part closed on integer millimeters, named by its parameters;
- **facade details** (`details.py`, after the grammar, on solid wall, off every mount,
  each placed only where `envelope.fits`): corner downpipes (AG3's pipe at the convex
  corners), fire escapes on three to eight floor residential, mixed and hotel buildings and
  shopfront rows (flats over the shops) of the eras that had them, kitchen exhaust ducts
  for food and bar units on a back facade,
  louvered wall vents by grime, cable conduits along a floor line by grime and low wealth,
  CCTV cameras over doors by danger. The line: AG3 keeps its street fronts, mounts and
  blind-wall downpipes; AG8 keeps every facade prop M6 places (AC units, wall lights, signs,
  awnings, scaffolding, overhead cables, ivy);
- **skybridges** (`connections.skybridge`, the skybridge stage): every model skybridge a
  piece of its own in its frame (x along its line, 0.15 m into each facade), by kind:
  enclosed (deck on a box girder, glazed walls between mullions, roof, lit soffit, collars),
  stack (a floor and a spandrel band per level), open deck (M3p's podium decks: paving,
  glass balustrades, planters), catwalk (a grating on two Warren trusses), cable (a light
  deck under two catenaries); packs `connections/<tile>.glb`, the manifest's `skybridges`,
  `unreal_contribution.connections.json`. In the briefs a skybridge's deck is in the
  building frame (M13: from each one's base);
- **landing doors** (`connections.landings_of`, `landing_ops`): the floor a skybridge lands
  on is a door row of its mass (sill 150 mm), the landing an opening of the bridge's width
  with a frame and two glazed leaves (at least 0.9 m wide for a catwalk or cable bridge,
  into a corner pier where the bridge lands there); a wall too thin for windows still takes
  the door where its mass reaches 0.5 m in behind it (`shell._depth`: a notch elsewhere in
  the footprint does not make the wall thin), and a mechanical floor a bridge lands on keeps
  its windows.
  A bridge landing at the ground floor (on M13's slopes, an open deck from a building
  standing higher) meets the street front; a deck off every floor line of its mass (M3's
  floor grids apart) is reported, not failed (`landing_records`, `why`);
- **portals and sky stations** (`connections.portals`, `station`, `mouth_frames`): where a
  sky tube passes through a tower, every mass across the portal's floors is split there and
  its portal storey cut by the tube's corridor (its top line from M5, 1 m clear round the
  7 m section, a sky station's platform footprint); the corridor's walls lined, a lit frame
  at each mouth that has room for it, the station's platforms on both sides of the tube
  with tactile edges. A tube that meets no mass at the portal's height (between a
  megabuilding's towers) has nothing to cut. No balcony or other part standing out of a
  wall comes within the tube's clear radius (`connections.in_tube`), as none enters a
  skybridge's corridor (`parts_off_portals`, `parts_off_bridges`);
- **decks and courts**: M3p's tower decks paved with glass balustrades and planters; a
  court on the ground paved, planters at its corners, galleries at the podium's floor
  lines;
- **briefs** (`BRIEF_VERSION` 2): `clearances` (the corridors of skybridges, guideways with
  their trains and sky tubes passing near the building, in its frame), portals with their
  tube's lines, diameter, station and platform.

**Checks** (`asset_checks`): `asset_clearance` (nothing a building adds inside a corridor,
every portal open; `envelope.clearances`; a tower's own sky tube is held to its portal's
test, the corridor's margin there being the lining, frame and platforms), `asset_roofs` (every roof item an asset, every
green roof of 4 m2 or more built, every portal cut or passing, every sky station with its
platforms), `asset_landings` (a door wherever a skybridge meets a floor line),
`asset_skybridges` (every skybridge a closed mesh); the envelope check knows roof
equipment (on a roof or inside the masses), courts, copings; a mount in a landing door is
counted apart (`in_landing`: M6 does not know where the bridges land). Every detail is
placed only where `envelope.fits` (its family's reach and its slots', as it may be merged),
and AG4's detail slots reach as their families. AG3 fix: a door `rehome` moves never slides
along its facade into a court (one Vesper Bay unit door, blocked by a neighbor there).

**Exporter** (`docs/unreal_export.md`, "From AG4"): roof equipment one entry per tile
(`roofs.<tile>`, parts only, a building id per instance, no collision), buildings' `replaces` the
blockout green-roof objects whose every green area they built (`green_replaces`), the
skybridges' contribution (an entry per skybridge by id, complex collision, `links`), a
stage 2 entry's `links` on its actor and tagged `cg.link=` by the importer
(`citygen/unreal.py`, `citygen/ue/import_city.py`); tests without Unreal. AG6: every new
slot in the catalog; the connections packs in the texel density check and `materials.json`.
Previews: `assetgen materials preview` draws the skybridges and leaves out the blockout's
skybridges and replaced green roofs; `--views city_full` every shell at once, textured. Its
import of a whole city was quadratic in Blender (the importer's temporary objects and the
replaced materials removed one by one, and AG6's materials set on slots linked to the mesh,
each of which walks every object of the file): they go in one batch per import now, and
the materials on the object wherever no other object draws its mesh (AG2's parts and AG8's
families go through geometry nodes, which take the mesh's materials;
`ag6_preview.import_glb`).

**Samples** (every check passes in each: the eleven building checks, AG7's streets, AG8's
props, AG6's materials; 4 workers on the shared Mac):

| City | Buildings | Shell triangles | Roof forms (mansard / pagoda / hip / gable / sawtooth / barrel) | Roof items (AC / tank / antenna / penthouse / helipad / AV pad; billboards) | Green roofs | Skybridges (enclosed / stack / open deck / catwalk / cable) | Landing doors (off a floor line) | Portals cut / passing, sky stations | Build |
|---|---|---|---|---|---|---|---|---|---|
| Vesper Bay | 5,793 | 31.97 M | 1,115 (969 / 38 / 24 / 26 / 50 / 8) | 15,597 (12,110 / 1,100 / 818 / 222 / 19 / 42; 1,286) | 494 of 494 | 258 (60 / 1 / 77 / 86 / 34) | 513 of 516 (3) | 14 / 6, 2 | 4:45 |
| Greyhook | 2,671 | 17.58 M | 293 (258 / 0 / 0 / 8 / 18 / 9) | 7,789 (6,176 / 672 / 75 / 308 / 0 / 11; 547) | 430 of 430 | 170 (43 / 0 / 127 / 0 / 0) | 338 of 340 (2) | 8 / 6, 1 | 1:56 |
| Cragmouth | 6,777 | 34.07 M | 1,269 (1,124 / 59 / 25 / 32 / 29 / 0) | 18,553 (13,974 / 1,229 / 1,109 / 556 / 11 / 34; 1,640) | 338 of 338 | 279 (75 / 0 / 54 / 99 / 51) | 533 of 558 (24, 1 at a ground floor) | none | 7:00 |
| Vesper Bay Decks (checks only) | 5,856 | 32.32 M | 1,024 (917 / 26 / 23 / 23 / 28 / 7) | 15,850 (12,267 / 1,109 / 836 / 249 / 16 / 36; 1,337) | 494 of 494 | 266 (57 / 1 / 81 / 84 / 43) | 531 of 532 (1) | 10 / 11, 2 | 6:48 |

Facade details (Vesper Bay / Greyhook / Cragmouth): fire escapes 143 / 20 / 147, kitchen
ducts 622 / 322 / 834, cameras 880 / 431 / 831, wall vents 2,998 / 763 / 4,114, conduits
1,739 / 694 / 2,026, corner downpipes 3,867 / 3,965 / 2,545; access huts 149 / 3 / 144,
skylights 874 / 452 / 1,047, roof vents 6,344 / 3,924 / 8,357. Skybridges 88,596 / 35,256 /
103,080 triangles. No sample has a roof item under a corridor (`roof_items_lowered`; the
tests build one). Builds: `assetgen build` whole (tiles, checks, streets, props, materials),
with other sessions' Blender runs on the machine. Images: `docs/progress/AG4/README.md`.

**Goldens**: written again on the Mac (`tests/assetgen/goldens.py --builds`, then
`--sections ag1 vesper ag6` after the last shell change, which moved nothing): briefs v2
change every brief (clearances, portal lines, skybridge decks in the building frame), so the
small city's briefs, the five samples' briefs and the Vesper Bay brief hashes move; AG4
changes every shell (roofs, details, landing doors), so the small city's asset digest and
the Vesper Bay buildings move; the buildings' contribution (roof equipment entries, green
roof `replaces`) and `materials.json` (AG4's slots) move AG6's digest. The props golden had
gone stale on main (main's own code writes `9ea0...` for the small city, the golden held
`3f78...`); main wrote it again meanwhile, to the same value, and AG4 changes nothing
there. AG7's streets golden is unchanged. After main's AG2 and AG6 Unreal check
(building parts without collision), the roof equipment entries and their parts say
`collision: {"none": true}` too, which moves the small city's file digest and AG6's
digest again (the buildings' contribution is in both).

**Found on the way**:
- A small-city tower whose footprint has a 1 m notch measured 0.3 m thick (the ring's
  least width), so its skybridge got no door: the door now asks how far the mass reaches
  in behind the wall it lands on (`shell._depth`).
- Vesper Bay Decks' sky tube passes megabuilding towers whose balconies reached into its
  clear radius beside the portal: such parts are dropped (`parts_off_portals`: 15 there and
  in Vesper Bay, 4 in Greyhook).
- `assetgen materials preview --views city_full` took over an hour on Vesper Bay without
  getting through the import (three quadratic steps in Blender, above).
- M6 places facade AC units where M3p's podium decks land (24 in Vesper Bay and Cragmouth,
  6 in Greyhook); the landing door wins and the mount check counts them apart, while AG8
  still draws the unit there (the city's to move).
- M5 puts a portal on megabuildings whose tube runs between the towers over the podium
  (6 in Vesper Bay and Greyhook, 11 in Vesper Bay Decks): nothing to cut, counted as
  passing.
- A few skybridge decks meet a building between two floors (M3's floor grids apart; on
  Cragmouth's slopes two buildings seated at different heights): reported, not failed.

**Exporter**: as above; `tests/test_unreal.py` (`test_stage2_skybridge_links`,
`test_stage2_takes_assetgen_roofs_and_skybridges`, and `test_stage2_from_assetgen` knowing
the roof equipment entries, which have no node). Unreal check (`docs/progress/AG4/unreal/`):
skybridges at their pivots with their links, floors walkable, reaching both facades; roof
equipment counts right, `NoCollision`, nothing floating; replaced green roofs gone. Open
from it: the hulls close the landing doors, and the sky station platforms lie inside their
tower's hull.

**Open.** For AG5: one mechanical penthouse family (variants by era), no dormers on the
pitched roofs, the plinths on slopes still one block (the landings at a ground floor and
the shopfronts over a plinth wait for the steps). In Unreal a building collides as its
masses' convex hulls, which close the landing doors: a walk across a skybridge meets the
facade (the landing floors want the street front's drawn collision, or hulls cut at the
door). Fire escapes are not
put on shanty stacks (their own clutter does the part). The blockout green-roof objects
that also draw a lawn stay in Unreal under AG4's beds (their plates sit under the gravel
border, so nothing flickers). Shell vertex colors and trim-sheet UVs stay open from AG3. The whole-city previews
draw AG8's props only near a perspective camera (AG6's preview), so parks read bare
there. Mac = x86 waits for the deferred determinism check.

## AG5: types, landmarks and slopes

**Built.** Generators per M3 type, heroes for the landmarks, buildings on M13's slopes, the
complex families' check and the art-direction loop, in the shell builder's passes
(`assetgen/buildings/types.py`, `heroes.py`, `slopes.py`, the part kit's AG5 families in
`typeparts.py`) and `assetgen/review.py`:
- **type generators** (`types.GENERATORS`; `pre` after the massing articulation, `mass` in
  the mass loop in place of the grammar, `post` after the masses): shanty stacks (lean-to
  sheet roofs over their top storeys, tarps on poles, water barrels, rough fire escapes and
  ladders up the stacks, stilt balconies), megablocks (antenna farms on the towers, service
  risers up their back walls, a neon band along the podium), warehouses and yards (canopies
  over loading doors, ridge monitors), sheds (open sides: the roof on steel columns two
  bays apart, walls only where a neighbour stands; doors recorded as open sides), hangars
  (a sliding door across the apron facade, its facade kept blank), labs (fume stacks),
  villas (a chimney through the attic, a pergola on a lower roof), terraced rows (planters
  and rails on every terrace), temple halls (a colonnade of lacquered columns on stone
  bases round the hall, the hall set back behind it, eaves over every tier, stairs cut
  into the platform, a finial), pagodas (eaves over every tier, a finial), gate houses
  (a canopy roof all round, a beacon), terminals and stations (a vaulted roof, canopies),
  control towers (the cab: a glazed band leaning out, mullions, a roof with a radome and
  antennas; a lit slot up the shaft), parking structures (ramps as sloped decks), straddle
  buildings (transfer girders under the span, lamps); the rest of M3's types stay the
  general grammar's. Everything a type adds goes through `types.put`: only where the
  envelope allows it (`envelope.fits`) and off every skybridge, guideway and sky tube
  corridor; counted (`stats.type_features`, by kind), the record's `generator` names it;
- **AG4's leftovers**: the mechanical penthouse by era (`roofs.PENTHOUSE_STYLE`: deco,
  screen, block, shed, louver); dormers on gable, hip and mansard roofs of the eras that
  pitch them (`types.dormers`: gabled or shed dormers one per 4.2 m on the long slopes,
  small gabled ones on a mansard's steep slope where the attic leaves room); shanty fire
  escapes (the shanty generator); collision that leaves the landing doors open
  (`collision.py`: a mass a skybridge lands on is cut into storeys at the door's floor and
  head, the door's storey notched the door's width and `VESTIBULE_MM` 2.5 m deep); a sky
  station whose tube passes beside its tower, not through it (M5 leaves Delta Megacity two),
  gets its platform there (`connections._beside`: the station's footprint on the tower's
  side of the tube and a deck across to the wall, `STATION_LINK` 6 m at most, cantilevered
  or resting on a roof up to 3 m under it, its floor under the tube's lowest point over the
  station; the envelope check lets the `platform` slot reach the station);
- **heroes** (`heroes.py`; every landmark and M3's megasite wheel): the general shell of
  the landmark's masses with its era system by kind (`systems.LANDMARK_SYSTEM`), its
  palette from the spec's landmark entry (walls the darkest colour, trim the lightest, the
  accent its most saturated) and per kind: the megatower's light seams up every arm tip,
  aviation lights on the tiers, sky gardens on the setbacks, a halo crown and a needle;
  the spire's seams at the octagon's corners, collars, a needle with rings and a beacon;
  the arcology's planted terraces with glass rails on every step, a glazed space frame
  over its atrium and a mast with dishes; the wheel built whole (twin rims tied by beams,
  rim lights, spokes to a hub and axle, 24 to 32 gondolas, lattice legs, a crossbeam).
  Every hero has a U2 mask (scope 13.2): 512 px, R grime (from the ground and washed down
  under every setback), G leaks (under its windows' sills), B wear (its corners and roof
  edges), integer-hash noise from AG6's library, in the hero UV (UV1 on every non-glass
  slot: u the UV0's u over its longest perimeter, v the height over the building's),
  written as `assets/textures/hero/<id>.png`; budget class `hero`;
- **slopes** (`slopes.py`; the brief's new `terrain`: the ground along every edge of a
  mass on the base, every metre, 0.3 m out): each facade's plinth in steps of about 4 m at
  their lowest ground (0.15 m risers), mitred at the corners, from 0.3 m under the step up
  to the base; doors and shopfronts at grade (lowered to the ground where it falls 0.3 m
  or more, into the plinth whole where they would end under the base, the band putting
  windows in their place; raised onto the ground where it rises 0.2 m or more, their head
  up to the band's top under what is mounted over them; narrowed to the stretch that can
  be raised where the hill climbs across a wide shopfront); lower-storey windows where a
  step is 2.7 m or more under the base; retaining skirts where the hill stands against a
  wall; the band's ground-row windows the hill would bury left out;
- **complex families**: twin towers one design to the last step (no member step on the
  continuous genes); clusters, campuses, bridged pairs and megasites share their discrete
  genes as before;
- **checks**: `asset_types` (every building by its type's generator, every hero with its
  mask; types the generators do not list counted apart), `asset_families` (the members of
  a family share the discrete genes of every group whose system they share; twins every
  gene), `asset_slopes` (every building whose plinth is 0.3 m or more stands on a stepped
  plinth; what the fronts did at grade counted);
- **art direction**: `assetgen review BUILD --spec S [--prev P]` writes `review.md` and
  `review.json` (the failed checks of every stage, numbers per district: eras, facade
  systems, type generators, wear; spec changes since the previous round; the previews to
  open; what to change in the spec for what one sees), `assetgen spec diff A B`; the
  skill's step 6 runs the rounds.

GEN_VERSION "ag5.0" (ag5.1 since the Unreal check's open shed fix), GENOME_VERSION 5;
briefs unchanged on flat ground (a hilly city's briefs gain `terrain`, BRIEF_VERSION stays
2).

**Exporter** (`docs/unreal_export.md`, "From AG5"): a hero's building entry carries `hero`
(kind, accent) and a `materials` map of its own (`<slot or era material>#<id>`: its U2 mask
`city.hero.<id>` as `HeroMask`, `HeroMaskOn` 1 on every slot of a textured opaque master;
its accent on its light slots, with or without AG6's library), its shell and front UV1 in
the hero UV; a building on M13's slopes carries `plinth_m`. `citygen/unreal.py` takes an
entry's `hero` and `plinth_m` onto its actor (in its hash; `stage2.counts.heroes`);
`citygen/ue/import_city.py` tags them (`cg.hero=<kind>`, `cg.plinth=<m>`) and gives the
textured masters `HeroMask` (sampled on UV1) and `HeroMaskOn` (0 by default) after their
surface (`HERO_CODE`: grime darkens, leaks stain, wear lightens), `STAGE2_VERSION` 6. The
buildings' hulls are notched at the landing doors (no exporter change: convex pieces as
before). Tested without Unreal by `test_stage2_heroes_and_plinths`; the Blender preview
draws the same (`ag6_materials._hero` on `UVMap.001`). Unreal check
(`docs/progress/AG5/unreal/`): Cragmouth and Greyhook imported and imported again; the
megatower and the wheel tagged `cg.hero=` with the mask on UV1 and `HeroMaskOn` 1, the
masters at `STAGE2_VERSION` 6, no other building with it on; Cragmouth's plinths meet the
terrain (732 of 976 corners at the wall, 210 buried uphill, 30 floating over a lower street);
landing doors open 2.5 m in (332 of 340 in Greyhook); open sheds' hulls blocked the walk
under the roof, fixed there (an open shed collides from its roof's underside, GEN_VERSION
ag5.1). Open from it: Cragmouth's 63,700 Nanite meshes overrun Unreal's root pages on the
Mac, so it cannot be played as exported; doors on slopes behind M13's retaining walls
(Greyhook's doors 1,989 of 2,000 at grade, Cragmouth's 325 of 710); the sky platforms beside
a tower have no collision; station platforms inside their tower's hull and garage mouths as
in AG4.

**Samples** (4 workers, 3 where the shared Mac was short of memory; every check passes in
each: the fourteen building checks, AG7's streets, AG8's props, AG6's materials):

| City | Buildings | Shell triangles | Type generators (buildings; features) | Heroes | Families (twin towers) | Dormers | Landing doors | Sky platforms beside a tower | On a plinth (stepped facades / skirts; doors lowered / raised / narrowed; buried) | Build |
|---|---|---|---|---|---|---|---|---|---|---|
| Vesper Bay | 5,793 | 34.52 M | 17 (2,598; 8,170) | megatower | 8 (1) | 331 | 513 of 516 | 0 | flat | 2m29s |
| Greyhook | 2,671 | 19.05 M | 14 (1,426; 4,227) | wheel | 7 (0) | 401 | 338 of 340 | 0 | flat | 1m19s |
| Cragmouth | 6,777 | 37.23 M | 10 (2,520; 11,882) | megatower | 4 (0) | 157 | 533 of 558 | 0 | 4,724 (33,923 / 30,123; 5,589 / 4,502 / 634; 2,196) | 4m31s |
| Delta Megacity | 5,417 | 35.21 M | 10 (2,099; 10,155) | megatower | 7 (1) | 154 | 647 of 652 | 2 | flat | 3m02s |
| Nexus City | 6,519 | 35.35 M | 19 (2,757; 11,107) | megatower, spire x3, wheel | 12 (1) | 340 | 468 of 474 | 0 | flat | 3m09s |
| Vesper Bay Decks (checks only) | 5,856 | 34.78 M | 17 (2,546; 9,373) | megatower | 8 (1) | 280 | 531 of 532 | 0 | flat | 4m20s |

On a plinth: buildings whose ground falls 0.3 m or more round their base (every one on a
stepped plinth); buried: doors and shopfronts the hill covers where it climbs past a whole
ground storey (left in place, counted). Build: the whole `assetgen build`.

**Art direction**: two rounds on Vesper Bay as the art director's stand-in
(`docs/progress/AG5/review/`: each round's `assetgen review` sheet, notes, before and
after). Round 1 found the Corporate Core's gold and red brand-coloured towers (an owner's
first two brand colours can paint whole walls), the spaceport's amber parking decks,
The Stacks without the capsule stacks the spec asks for, and Old Town's roofs nearly all
flat; round 2's spec moved the owners' accents to third place (trim only), weighted the
heritage era's pitched roofs two in four and raised The Stacks' capsule weight and wear.
The core and Scholar Isle now read as quiet glass and Old Town's pitched crowns went from
963 to 1,409; The Stacks' capsules did not come (capsule stacks are built only up to 40
floors, `systems.FLOORS`, and its towers are taller). The round 2 spec is now
`cities/vesper_bay/asset_spec.json`.

**Goldens**: written again on the Mac (`tests/assetgen/goldens.py --builds DIR --sections ag1
ag6 vesper`): every shell moves (the type generators, heroes, dormers, penthouse styles,
the collision notches at landing doors), so the small city's asset digest and the Vesper Bay
buildings move; the buildings' contribution and `materials.json` (AG5's slots, hero
materials) move AG6's digest. Briefs on flat ground are unchanged (the samples' brief
goldens hold); a hilly city's briefs gain `terrain`. AG7's streets and AG8's props goldens
are unchanged.

**Found on the way** (the city's, stage 1's to look at):
- M3's arcology leaves its top tier with no area and its crown 56 m over the last tier (the
  sample with an arcology made for the renders, Vesper Bay with The Stacks' landmark an
  arcology); AG5 leaves out a hero's unsupported masses and moves their roof items onto the
  roof under them (`hero_masses_unsupported`, `roof_items_moved`).
- M5 places two of Delta Megacity's sky stations (Corporate Core, Midtown) where the tube
  passes 1 to 3 m beside the tower at the station's height, on a track that climbs 1.5 m
  along the platform; AG4 built a platform only in a cut portal, so those stations had none
  (AG4's `asset_roofs` failed on them; Delta was not one of AG4's samples).
- M3 puts some temple halls' main entrance at a corner of the hall; behind AG5's colonnade
  the door comes onto the entrance's own wall, 2 m from the corner.

**Open.** For AG9: capsule stacks over 40 floors (The Stacks' towers); a hero glass darker
than AG6's interior-mapped glass (the megatower reads grey-blue, not the brief's
near-black); openings the hill buries where it climbs past a whole ground storey
(Cragmouth: 2,196 doors and shopfronts, left in place and counted:
`openings_buried`); an entrance on the uphill side of such a storey wants the floor above
(AG3's band is the ground floor only). The whole-city 8K renders stay AG4's (AG5 changes
read at street and district scale). Mac = x86 waits for the deferred determinism check.

## AG6: materials and textures

**Built.** Package `assetgen/materials/` (CLI `assetgen library [OUT] [--density 512]
[--workers 3] [--only ...]`, `assetgen materials preview BUILD [--views ...] [--night |
--only-night] [--width W] [--eye X Y Z --target X Y Z]`, `assetgen materials board OUT`;
`assetgen build` runs the stage after the street packs, `--no-textures` keeps AG1's flat
materials). Everything is generated in numpy and PIL (decisions 13.1, 13.3, 13.8), pixel for
pixel the same on every run:
- **Noise and surfaces** (`noise.py`, `surfaces.py`): integer-hash value noise, fbm, ridged
  noise and Worley cells (F1, F2, cell ids) on lattices that wrap at the tile's edge, warps,
  smoothsteps and wrapped blurs, all in elementwise float32 (no transcendentals, no float
  reductions). A surface is color, height, roughness, metallic, tint mask and occlusion; its
  generators: board-formed concrete, plaster and stucco, brick (running and English bond),
  precast panels, ribbed and corrugated metal, sheet, fabric, timber, paint, brushed and
  perforated metal, louvers, stone, flat roofs (membrane, gravel, tar), tiles (square,
  running, shingle, cobble), asphalt, grass and gravel; stains, rain streaks, grain, mottle and
  cracks layered on any of them. `pbr.py` packs a surface into base color (height in alpha),
  an OpenGL tangent normal and occlusion-roughness-metallic (tint mask in alpha), and gives
  each set its `ref` (the mean linear color where the mask is 1).
- **Library** (`library.py`, `atlases.py`, `interiors.py`): 113 tileable sets, 60 of them per
  era (concrete, plaster, brick, panel, cladding, roof in each of the ten eras, `ERA_LOOK`),
  the rest shared building surfaces (spandrel, trim, structure, metals, louvers, perforated,
  shanty patches, timber, shutters, sills, roof tiles, pods) and street surfaces (asphalt per
  class, patches, paint, cast iron, tactile, ten paving families, curbs, formed concrete,
  stone, glazed tiles, steel, ballast, lawn, containers, tanks, pads); 14 atlases: a trim
  sheet per era, the decal atlas (16 cells: grime, leaks, rust, cracks, graffiti, posters,
  stickers, moss), the road atlas (16 cells: oil, cracks, patches, tar snakes, skid marks,
  manhole, drain, arrows, puddle, sand, dust), the window interiors and a 64 m macro map. A set
  covers 1 to 4 m at the spec's `texel_density_px_m` (512, decision 13.4) on the street band
  and half that on flat roofs, so every map is a power of two. Made once per density in
  `~/.cache/cybergen/assetgen_library/d<density>` (or `$ASSETGEN_LIBRARY`) by up to 3 worker
  processes and kept while the generator's code hash is unchanged; `library.json` lists every
  file with its decoded-pixel sha256. At 512 px/m: 658 MB of PNG, about 969 MB cooked with
  mips and block compression, 59 to 80 s on the M4 with 3 workers (167 s while other builds
  ran).
  Not in git: each build links it as `BUILD/assets/library`.
- **Window interiors** (`interiors.py`, the redesign PR #41 asked for): rooms drawn in
  one-point perspective (the back wall at `BACK` 0.5 of the window, floor, ceiling and side
  walls) by a small ray caster, six uses (office, apartment, capsule, shop, club, warehouse)
  by eight variants, by day and lit by night, in one atlas each. The glass master needs no data
  per pane or per vertex: UV0 is meters along the facade and up from the base, so a room is a
  cell of the building's grid (its bay wide, a floor high, Custom Primitive Data 23 and 24),
  the view ray goes into the cell's box in the facade's tangent frame, and the point it hits is
  looked up in the atlas; a hash of the cell picks the variant, whether it is lit (the
  building's lit ratio, at 0.35 to 1 of full brightness) and its blinds. Shared pane corners,
  split panes and any triangulation give the same room, so the white triangles and sawtooth of
  the per-pane design are gone by construction. Storefronts always show the shop row. AG1's
  UV1 and window ids on glass are no longer read.
- **Signage** (`signage.py`, `glyphs.py`): per city, a cell for every M11 sign slot: the name
  of the place in its unit (bar, club, clinic, vendor, arcade), else a shop name from M11's word
  lists with a use word, a neon band's district name, a lobby's brand (an owner of 8 or more
  properties or a corporate faction) or building name; in a script drawn from the district's
  weights. Latin as written; Cyrillic, katakana and Hangul transliterated by syllable; Hanzi-like
  and Devanagari-like signs composed from strokes (decorative, not words); all from in-repo
  stroke shapes, as neon tubes, lightboxes or LED rows in the district's neon colors. Pages of
  4096 px (`textures/signs_wide_<k>.png`, `signs_tall_<k>.png`), a logo per brand, two ad pages
  (16 ads each, holo variants), `signs.json` (cells with their UVs in glTF's convention, slot
  to cell). Vesper Bay: 15,448 slots on 411 sign texts (165 wide, 246 tall), 15 brands.
- **Catalog and parameters** (`catalog.py`, `params.py`): every building slot (AG1's and
  AG2's) and street slot to a master and a set; walls and roofs per era (`ERA_SLOTS`, keyed
  `<slot>@<era>`, a building's entry maps its slots to its era's). Masters: `facade`, `metal`,
  `concrete`, `road`, `glass`, `neon`, `sign`, `decal`, plus AG1's and AG7's `opaque`,
  `emissive`, `translucent` and `foliage`. A tint replaces the set's `ref` where the mask is 1
  and leaves mortar, joints and rust as they are. Per building, seven channels after AG1's 23
  (`params.CPD_EXT`): room width, floor height, interior row (by use and type), streak
  strength, building top, blinds share, era index.
- **Contributions** (`contrib.py`): `unreal_contribution.buildings.json` and `.streets.json`
  gain `textures` (file under `library/` or `textures/`, pixel hash, kind color, normal or
  mask, sRGB), textured materials (master, set, textures by parameter, scalars, vectors) and
  the entries' era `materials`; `unreal_contribution.materials.json` carries the sign pages
  and the decal material. `materials.json` is the same table for the Blender previews.
- **Checks** (`checks.py`, in `materials_report.txt`): `texel_density` reads every pack's
  UV0 (the shells, AG2's part packs in their own frames, the street pieces) against the set it
  shows: per slot, at least 99.5% of the textured area at 0.75 of the
  band's density or better (buildings 100% in every sample; streets 99.5 to 99.9%, the rest
  tank cylinders, a few curb and barrier sides with plan UVs and the outer edge of tight
  curves, listed by slot); `texture_budget`: library under 2.5 GB cooked and 7 GB source, a
  city's sign pages under 0.3 GB cooked (Vesper Bay 69 MB).
- **Blender** (`assetgen/blender/ag6_materials.py`, `ag6_preview.py`, `ag6_board.py`): the
  same masters as node trees (tint over ref, macro, grime from the foot of the wall, streaks
  from the decal atlas, road stains per 8 m cell, the interior ray march, night switch), the
  previews on the blockout's `city.blend` with the shells and street packs, sign quads on the
  slots near a street camera and the street lights lit by night; boards per era.
- **Exporter** (`citygen/unreal.py`, `citygen/ue/import_city.py`, `STAGE2_VERSION` 4,
  `TEXTURE_VERSION` 1): textures imported once per pixel hash into `/Game/CityGen/Core/Textures`
  (the library, shared by every city) or `<City>/Assets/Textures` (signs), normal maps with
  green flipped; masters built from Custom HLSL nodes (`SURFACE_CODE`, `ROOM_CODE`,
  `GLASS_CODE`, ...) with `MPC_CityGen.Night`; a material instance per material with its
  textures, scalars and vectors; an actor's era slots set by name. The manifest's `stage2`
  carries `textures` (asset, folder, hash) and each material's textures with their hashes, so
  importing again changes only what moved. Test `test_stage2_textures` (no Unreal).
- **Validation**: the eight samples built (every citygen and assetgen check passes),
  previews and boards looked at, `pytest tests/assetgen` and `tests/test_unreal.py -k "not
  unreal_import"` pass. Goldens: `ag6` in `tests/assetgen/data/golden_hashes.json` (decoded
  pixels of seven maps of a 32 px/m library, the small city's material files);
  `golden_streets.json`'s contribution hashes and AG1's small-city contribution moved on
  purpose (textures, materials and CPD in the contributions); every pack is unchanged.
- **AG2** (merged before this): every slot of `systems.SLOTS` has its own catalog entry (a
  test holds it); its part packs are in the density check; the roof tile set is on the street
  band for its tiled eaves.
- **For later**: vertex colors in the shells (grime under sills, edge wear), AG3's; UV1 and window ids on glass can go; parts mapped onto the trim sheets
  (AG3); decals placed from the decal atlas (AG3). AG8's sign meshes now show AG6's pages
  and its props and plants take library sets (AG8's entry, "On AG6"). OFL fonts for
  real Hanzi, Hangul, kana and Devanagari (decision 13.3); the Unreal check of the masters
  (`docs/progress/AG6/README.md` lists what to look at).

Outputs: [`docs/progress/AG6`](progress/AG6).

## AG7: street elements

**Built.** Package `assetgen/streets/` (CLI `assetgen streets BUILD [--spec S] [--workers N]
[--force]`, the short form of `assetgen streets make`; `assetgen streets seam BASE REGEN
--district NAME`):
- **Pieces** (`pieces.py`, `build.py`): one per citygen id (road segment, sidewalk, crosswalk,
  junction, bridge, column, tunnel, open approach, portal, vent, quay, waterway, transit
  structure, station structure, megasite element group, M13 retaining wall), gathered into the
  canonical inputs its maker reads (the entity, the neighbors it meets, its district's style,
  the ground under it); its hash is digest(maker, version, inputs). A tile's hash is that of
  its pieces' hashes, `STREETS_VERSION` and a hash of the street code itself, so a code change
  remakes every tile and an unchanged tile is neither made nor written. Up to 4 worker
  processes (`ASSETGEN_WORKERS`), tiles assembled in sorted order.
- **Mesh kit** (`kit.py`): integer millimeters in each piece's frame (origin the middle of its
  box on the 0.01 m grid, z 0), grids along a road (`grid`), polygons (`poly`, `poly_map`,
  triangulated by AG0's exact triangulator), swept cross-sections (`sweep`, the profile
  clockwise for outward faces), walls, boxes, oriented boxes, beams and cylinders; every
  triangle with an expected facing drops when it folds over (a sharp bend's inner edge) and
  when it is degenerate; normals summed from exact integer cross products; `check` per slot
  (degenerate, duplicate, winding: no directed edge used twice and explicit normals that agree
  with their face, indices, UV and normal ranges). Lean glTF (POSITION, NORMAL, UV0 in meters
  along the road, no UV1 or COLOR_0).
- **Roads** (`roads.py`): the carriageway between its junctions' cut edges (the first crossing
  of the centerline with the junction polygon; the cut edge's ends map onto the carriageway's
  corners), asphalt by class, lane lines, center lines, edge lines, stop lines 1.2 m before a
  crosswalk (else 1.5 m from the cut) and arrows from the model's lanes; manholes, drains and patches by the district's
  grime and wear; medians (curbed islands with lawn, highway barriers and outer guard walls);
  decks (a box girder sweep, parapets, expansion joints every 45 m, underside lights over 4 m)
  and embankments, chosen as the blockout chooses them (`deck_kind`).
- **Sidewalks, crosswalks, junctions** (`walks.py`): the slab in the district's paving family
  (`materials.PAVING`), granite or concrete curbs by era, the curb face, a back face to the
  lot (to the deck on a raised road), dropped curbs at crosswalks and at garage, loading and
  gate entrances (and parking), grates under the street trees; zebra or ladder crosswalks with
  tactile paving on the dropped curb; the junction polygon (holes under 4 m2 or touching the
  outline dropped, the height blended from each leg's cut edge by inverse distance, a deck slab
  under a raised junction) and the sidewalk corners between legs: the sector between two legs'
  sidewalk edges and M2's property-line fillet (`_corner`, replicated), less the junction
  polygon and the corners already made, by citygen's snapped overlays; walls only on edges used
  once. Vesper Bay: 4,370 corners, 13 left out (7 with no sidewalk on a leg, 5 with two legs
  cut by one edge, 1 whose fillet would not chain).
- **Structures** (`structures.py`): bridges by kind (girder with wall piers every 40 m over
  the water and abutments; named crossings an arch, or cable-stayed over a 250 m span with H
  pylons and stay fans; footbridges stone with an arch ring in heritage districts, else steel
  with railings; steps where their ramps are stairs; a named footbridge with no road gets a
  deck from its line); columns with pier caps; road tunnels (tile-lined walls, roof, soffit,
  light strips), portals (headwall, reveals, coping), open approaches (walls to a parapet over
  the terrain), metro and pedestrian tunnels (lined boxes with track or walkway), underpass
  stair wells, ventilation buildings.
- **Water** (`water.py`): quays (paving, coping, wall to the water, bollards every 12 m,
  stairs every 60 m), canal, basin, inlet and marina walls with copings; creeks keep their
  natural banks (declared, not missing).
- **Transit** (`transit.py`): elevated rail troughs with slab tracks and rails, monorail beams,
  maglev T guideways; sky tubes (floor and ribs Nanite, glass a separate non-Nanite entry
  `<id>.glass` with a LOD chain of 24, 12 and 6 sides at screen sizes 1.0, 0.25, 0.06);
  transit columns; station platforms, skywalks, canopies, covered walkways, elevator cores and
  concourses; M13's retaining walls.
- **Megasites** (`sites.py`): container stacks as instances of six liveries
  (`streets/parts.glb`, transforms in the contribution), gantry cranes, fuel tanks, launch
  pads and lattice towers, berths, rail tracks, truck gates, aprons and flats.
- **Exact replaces** (`ctx._blockout_keys`): citygen's own blockout functions (`_streets`,
  `_open_space`, `_sites`, `_tunnels`, and `_terrain` on an M13 model) run read only under
  `G.canonical()`, so each piece names the very objects M15 imports, and goes into the tile
  of the first of them.
- **Outputs**: `assets/streets/<tile>.glb` (a node per piece named by its id), `parts.glb`,
  `manifest.json`, `assets/unreal_contribution.streets.json` (AG0's format: one entry per
  piece with `replaces`, pivot, materials, Nanite, LODs, parts; `graphs.walkways` with the
  corrected z of every walkway on a raised road), `streets_report.json` and `.txt` (checks
  `street_coverage`, `street_meshes`, `street_replaces`, `street_budgets`, and stats);
  `preview_streets.png` (`preview.py`, drawn from the packs); street views in Blender
  (`assetgen/blender/streets_preview.py`: the blockout's `city.blend` with the replaced
  objects removed and the packs imported, its street cameras or `--eye/--target`).

**Ground (M13).** Written against M13's contract: a road on its `ground` grade line plus
its z profile, a junction at its node's `ground_m`, road tunnels and their portals and
approaches on their road's grade line, everything else on the finished terrain (bilinear as
M13's `Field.at`), ground 0 where the model has none. M13 merged into main near AG7's end
(main merged in; until then tested on its branch merged locally): Cragmouth builds with 12,729
pieces, every check passing, 1,280 retaining walls, 7 bored tunnels; a test lifts the small
city on a synthetic terrain; the flat samples are unchanged by M13.

**Samples** (M10 code, 4 workers on the shared Mac, stage time after loading the model):

| City | Pieces | Tiles | Triangles | Disk | Time |
|---|---|---|---|---|---|
| Vesper Bay | 10,955 | 148 | 1,187,649 | 74.8 MB | 6.2 s |
| Saltreach Free Port | 6,383 | 105 | 670,763 | 42.3 MB | 3.7 s |
| Delta Megacity | 10,489 | 137 | 1,185,401 | 76.1 MB | 6.9 s |
| Nexus City | 11,126 | 155 | 1,170,152 | 74.3 MB | 5.7 s |
| Greyhook | 4,590 | 90 | 605,711 | 37.1 MB | 3.1 s |
| Vesper Bay Pinned | 11,161 | 156 | 1,177,214 | 75.0 MB | 6.8 s |
| Vesper Bay Stacks | 11,540 | 157 | 1,227,541 | 77.5 MB | 7.4 s |
| Cragmouth | 12,729 | 130 | 1,226,030 | 83.6 MB | 8.5 s |

All four checks pass in every city; a rebuild with nothing changed takes 2 to 3 s and writes
no pack. Sidewalks are the largest share (Vesper Bay 441 k triangles), then roads (261 k),
junctions (180 k) and guideways (123 k). The scope's estimate of 10 to 20 M street triangles
per city was ten times what the packs need with markings as geometry only where they are.

**Greyhook after its reshape** (headlands and coves, builds on main since #35): 5,209 pieces
in 117 tiles, 666,112 triangles, 41.0 MB, 2.6 s; the table above is the earlier one-tip
shape. The reshaped coast gave an avenue two vertices 6 and 8 cm apart (5 mm off the line),
and the 9 m curb offsets swung round them, folding over each other and leaving one directed
edge in two triangles (`street_meshes`: winding 1). `roads.make` now makes a road whose mesh
fails that check again from its line without such micro-kinks (`Path.tidied`: a vertex under
0.5 m past the last kept one and within 2 cm of the line to the next one is dropped); a road
that passes keeps its bytes, so the goldens are as they were. Test
`test_road_with_a_micro_kink_is_made_again_from_a_tidied_line`.

**Regenerations.** M10's eight district regenerations over copies of their base packs write
17 to 34 tiles of 90 to 157; every changed piece is explained by its own entity or one it
reads (a junction, crosswalk, tree or door) changing in either build, the farthest 20 to
87 m outside the district, and no tile without a changed piece is written
(`docs/progress/AG7/regenerated/seam.json`).

**Determinism.** Same bytes for 1 and 3 workers and under another `PYTHONHASHSEED`; Vesper
Bay's, Nexus City's and Vesper Bay Stacks's packs, parts and contribution byte-identical on
the Mac and in `citygen-x86`, where the small test city's tests and golden pass too. Goldens
in their own file, `tests/assetgen/data/golden_streets.json` (the small test city and Vesper
Bay, its six heaviest tiles named), written by `tests/assetgen/streets_goldens.py
[--builds DIR]`. Tests: `tests/assetgen/test_ag_streets.py` (10, and the micro-kink one above).

**Unreal.** No exporter code changed (AG1 owns it). `unreal_export.md` gains the street
contribution's format and what the exporter still needs: read it as a second layer-2 file and
drop every actor a `replaces` names; the masters road, opaque, metal, emissive, translucent
(two-sided, blended) and foliage; complex collision; non-Nanite meshes with LOD chains;
hierarchical instances for parts; walkway z from `graphs.walkways`; the new keys in the
re-import digests. Not run in Unreal. **Exporter** (after M15, with AG1's): all of it, the
street pieces as actors at their pivots in place of the joined blockout objects (complex
collision), the sky tube glass as LOD chains, container stacks as instanced actors; AG7's
sRGB slot colors made linear by the exporter. On the reshaped Greyhook one road piece fails
`street_meshes` (`rs.w1338n148`, one doubled directed edge). Results:
`docs/progress/AG1/unreal/`.

**Wiring.** `assetgen build` (AG1) is not on main yet: whichever of AG1 and AG7 merges second
makes it call `assetgen.streets.build.build(model, model_sha, BUILD/assets, spec, workers)`.

**Open.** Open spaces, green areas, ground and water stay the blockout's; markings and grates
are geometry a few millimeters over the asphalt until AG6's decals; river and sea banks have
no walls; the ramps of a named footbridge with no road are not in the model; M6's
`prop.barrier` blocks in highway medians stand on the road pieces' continuous barrier (AG8
should drop them where a road piece has one); the blockout's sea plane runs under the ground
over every tile and shows through the open approaches of road tunnels (a stage 1 fix; the
previews hide it with `--hide city.sea.`).

## AG8: props, plants and signs

**Built.** Package `assetgen/props/` (CLI `assetgen props BUILD [--spec S] [--workers N]
[--force] [--sheets DIR]`; `assetgen build` runs it after the streets, `--no-props` skips it):
- **Styles** (`styles.py`): five district styles from citygen's era per archetype, as AG7's
  paving follows it: sleek (corporate glass, clean tech, aerospace), civic (mixed, suburban
  and transit modern), heavy (brutalist, industrial), neon (neon retro) and old (heritage).
  Every draw is a blake2b hash of a key (`u`, `pick`, `choice`, `rng`), as citygen's
  `props._u`.
- **Prop variants** (`variants.py`): a generator per M6 kind, 4 to 12 variants per style
  (123 per style, 615 in all): street lights (masts, arms, heads, neon trims), wall lights,
  traffic signals, trash cans, bus shelters, hydrants, bollards, benches, kiosks, vending
  machines, food stalls with stools, planters, parked vehicles (12 per style from wedges,
  sedans, pods, hatchbacks, SUVs, taxis, vans, pickups, box trucks, kei cars and tuk-tuks),
  boats, barriers, railings, awnings, AC units, dumpsters, litter (bags, boxes and cans) and
  wall brackets, each style with its own forms, materials and colors. Meshes on integer
  millimeters with AG7's `Mesh` and props' own `shapes.py` (lathes, tubes by parallel transport,
  extrusions, catenaries); `shapes.check` as AG7's but without the shared directed edge rule
  (parts of one variant touch), and `dedupe` drops a triangle repeating another's corners.
- **Plants** (`trees.py`): 15 species, 6 or 8 variants each (108). Broadleaf trees (plane,
  maple, ginkgo, birch, linden, elm, oak, ficus) by space colonization (Runions, Lane and
  Prusinkiewicz 2007) in a species envelope: attraction points in the crown, nodes grown
  toward the mean direction of the points they are nearest (numpy elementwise distances and
  argmin), branch radii by the pipe model ($r^2 = \sum_i r_i^2$), chains swept as
  tubes, lobed leaf clumps at the twig ends in two tones. Pines by whorls with needle sprays,
  fan palms with pleated fans, date palms with leaflets, boxwood, scrub and sedum (ground
  cover), ivy in 1.5 m patches. A plant takes M6's species (else its type's), its variant
  from a hash of its id, scaled to M6's crown and height.
- **Exact props** (per tile): overhead cables (one to three catenary strands, lanterns in
  neon and old districts), scaffolding (tubes, boards and a net on the wall side) and market
  gates with their words, made in their tile's pack.
- **Signs** (`signs.py`, `glyphs.py`): an asset per M11 sign slot. Shop signs by the
  district style's looks: facade lightboxes (lit face, dark letters), panels (dark face, lit
  letters), neon (tubes along the strokes on a backboard with an outline) and channel letters
  on a raceway, on standoffs where the brief finds the wall farther; blade signs as
  lightboxes or neon skeleton frames. Billboards on facades and roofs
  (two-sided on roofs, a brand, a line and a logo), holo-ads over tower roofs (a translucent
  emissive screen, non-Nanite with a LOD chain at screen sizes 1.0, 0.3 and 0.08) and neon
  bands. Text: the POI's name where the slot's unit has one, else a shop name from the unit's
  use and citygen's name words; corporations' names on billboards. Fonts wait for decision
  13.3, so text is an in-repo stroke font: Latin and Cyrillic on a 4 by 6 grid, and generated
  glyphs for hanzi (boxes split into radicals of 2 to 4 strokes), kana, hangul (jamo blocks)
  and devanagari (under a head bar), the script drawn from the district era's weights. Neon text is four-sided tubes along
  the strokes, lightbox text flat strokes over an emissive face. Identical signs share one
  mesh (Vesper Bay: 15,448 slots, 15,439 meshes).
- **Placement** (`gather.py`): every prop's variant from its kind, its district's style and a
  hash of its id; AC units and wall lights on a bracket where the brief's mount (`gap_m`)
  is off the wall; awnings in 2 m segments turned to their wall; the M6 highway median
  barriers on an AG7 road piece with a median barrier are dropped (a `drop` entry per
  prototype); instances grouped as M15 groups its prototypes (`prop.<kind>.<tile>`,
  `plant.<type>.<tile>`), so each group replaces exactly one blockout actor. On M13's
  terrain a model z is measured from the ground where it stands, so a placement that hangs
  on a building or stands on its roof is lifted by the building's `base_m` (where AG1's
  shell stands) and anything else by the finished ground at its point, as the blockout
  lifts M15's instances (Cragmouth; a test on a synthetic terrain).
- **Outputs**: `assets/props/variants/<kind>.glb` (a family pack per kind, every style),
  `props/plants/<species>.glb`, `props/tiles/<tile>.glb` (exact props), `props/signs/<tile>.glb`
  (a node per distinct sign), `props/manifest.json`, `unreal_contribution.props.json` and
  `unreal_contribution.signs.json` (`docs/unreal_export.md`, AG8 section), `props_report.json`
  and `.txt`. A tile pack is made again only when the hash of its inputs or of the props code
  changes, a file is written only when its bytes do (an unchanged rebuild writes none), and
  the bytes do not depend on the worker count.
- **Checks** (`checks.py`): `props_coverage` (every prop, plant and sign slot has an asset
  or a drop), `props_families` (every kind and species used has its family), `props_replaces`
  (every M15 prototype actor replaced, computed with citygen's own `blockout.PROTOTYPES`),
  `props_meshes`, `props_budgets` (a variant 3,000 triangles, a plant 16,000, a sign 6,000;
  10 M unique triangles per city; 15,000 instances per tile, 300,000 per city).
- **Previews**: `assetgen props BUILD --sheets DIR` (variant sheets per style and one of the
  plants, `props_sheet.py`); `assetgen/blender/props_preview.py` (the blockout with AG1's
  shells, AG7's streets and the props as geometry nodes instances of the family packs, signs
  in place; `--night` adds lights at the lamps and glow at the signs).

**Samples** (main's specs, Greyhook reshaped, 3 workers on a Mac shared with other
sessions' builds, so the times vary; the props stage alone, after AG7's streets):

| City | Variants | Instances | Signs | Exact props | Unique triangles | Drawn triangles | Disk | Time |
|---|---|---|---|---|---|---|---|---|
| Vesper Bay | 723 | 90,048 | 15,448 | 1,902 | 7.37 M | 79.0 M | 400 MB | 18 s |
| Saltreach Free Port | 685 | 52,999 | 7,632 | 919 | 3.53 M | 41.6 M | 189 MB | 16 s |
| Delta Megacity | 715 | 92,928 | 14,983 | 1,620 | 5.98 M | 81.4 M | 342 MB | 30 s |
| Nexus City | 723 | 99,579 | 17,456 | 1,852 | 7.55 M | 97.7 M | 422 MB | 55 s |
| Greyhook | 715 | 48,162 | 8,183 | 471 | 3.68 M | 56.2 M | 209 MB | 23 s |
| Vesper Bay Pinned | 723 | 90,187 | 16,209 | 2,356 | 8.01 M | 98.5 M | 433 MB | 107 s |
| Vesper Bay Stacks | 723 | 90,742 | 16,219 | 2,337 | 8.02 M | 96.9 M | 432 MB | 48 s |
| Cragmouth | 693 | 105,364 | 19,694 | 2,462 | 8.88 M | 119.7 M | 489 MB | 37 s |
| Vesper Bay Decks | 723 | 98,688 | 17,249 | 1,948 | 7.96 M | 82.0 M | 434 MB | 96 s |

Every props check passes in every city, and every citygen build passes its checks. Signs
are most of the unique triangles (Vesper Bay 5.9 M of 7.4 M) and of the disk (they are
unique per slot); awnings, ivy, AC units and boxwood are most of the instances (Vesper Bay
29,330, 16,399, 7,468 and 4,682). Cragmouth, the largest, uses 8.9 M of the 10 M unique
triangle budget and 2,758 instances in its fullest tile. A city makes only the families it
uses (Saltreach Free Port has no food stalls or ficus, Delta Megacity no ficus, Greyhook no
ginkgo, Cragmouth no food stalls). A rebuild with nothing changed writes no file. Nexus
City's first build found two repeated triangles in one tile's meshes (`props_meshes`; that
build was gone before they were named); `pack` now drops any triangle that repeats another
in its slot, and the check names the nodes.

**Unreal exporter** (`citygen/unreal.py`, `citygen/ue/import_city.py`, surgical): M15's
prototype instancer keys are blockout keys for stage 2, so the props entries keyed by them
replace them (and `drop` entries remove them); instance transforms take a scale
(`[x, y, z, yaw, sx, sy, sz]`) and per-instance ids; a mesh record may carry
`shape_preservation` (`Voxelize` for plants, set in `finish2`, part of the mesh hash); a
`holo` master (translucent, emissive 3.0). Tests in `tests/test_unreal.py` without Unreal
(`test_stage2_props_replace_prototypes`, and `test_stage2_from_assetgen` counting the
replaced prototypes); not run in Unreal. What a check there should look at: the HISM counts
per kind against the report, plant Nanite with `Voxelize` (AG0's finding), holo-ad LODs and
translucency, the emissive neon at night, AC units and wall lights on their walls.

**Unreal check** (after the merge, a session of its own): Greyhook and Vesper Bay imported
with their props (25,837 and 46,354 actors, 785 and 1,818 s; again, nothing changed) and
checked. The HISM counts per kind and species equal the report, no M15 prototype is left, every instance stands at its model
position, plants are Nanite with `Voxelize` and read full from 600 m, holo-ads are
translucent three-LOD chains, neon and lit faces emissive (a night shot). Two fixes: plants'
instanced actors had collision (now `NoCollision`), and the check's traces down are tried
again while a freshly streamed cell's collision comes in. Results:
`docs/progress/AG8/unreal/`.

**On AG6** (after AG6 merged; one sign path, textures from the library):
- **One sign path.** AG6's signage (`signs.json`, `materials/signage.py`, `ad_slots` shared)
  decides every slot's text, script, brand, colors and page cell; AG8 builds the body. A
  flat face (lightbox, LED panel, blade box, billboard, holo-ad screen) is one quad showing
  its page cell on UV0 (upright: the cell's top on the face's top), material
  `page.<page>` (master `sign`, `SignTex` the page) or `holopage.<page>` (master `holo`);
  neon tubes and channel letters run along AG6's glyph strokes
  (`assetgen.materials.glyphs`), so AG8's own `glyphs.py` is gone and both stages write the
  same words. The look comes from the district style (neon, LED panels, channel letters on
  sleek facades, else lightboxes). AG6's preview drops its sign quads where AG8's signs
  stand, so nothing is drawn twice. Kept over the alternative (pages dropped) because a page
  cell carries the text at two triangles a face: Vesper Bay's signs fell from 5.9 M to
  1.2 M unique triangles and the props stage from 400 to 136 MB on disk. `assetgen props`
  on a build without the library (`assets/library`) still draws flat strokes on lit faces.
- **Textures.** Every prop, plant and sign slot maps to an AG6 master and library set
  (`catalog.PROP`, `PROP_PREFIX`, `prop_set`; a test holds it): painted and galvanized metal,
  rusty metal, concrete, plywood, tarp for awnings and stall roofs, pod shells for hulls,
  car paint, plastic, glass; emissive slots (neon, lit faces, lamps) have none. New library
  sets (`LIB_VERSION` ag6.2, 125 sets): `plastic`, `car_paint`, `metal_galvanized`,
  `metal_rusty`, three barks (`surfaces.bark`: furrowed plates, smooth with lenticels and
  peel for birch, ringed for palms) and five leaf clump sets (`surfaces.leaves`: broad,
  lobed, fan, needle, small; leaves on twigs from the middle, the tint mask the leaf cover).
  Every variant has UV0 in meters: lathes by arc length round the profile, tubes along
  their length, fans and roofs planar, curved awnings and shelter roofs along the arc
  (`shapes.arcs`).
- **Leaves** (the Unreal check's finding that clumps read as big flat polygons up close):
  each clump is two crossed cards (`trees._clump`, the second tipped 60 degrees), each
  showing a whole leaf tile; master `leaves` uses the set's tint mask as an opacity mask
  (masked, two-sided). Pines use cards for their needle sprays, shrubs, ivy and boxwood
  their own clumps; palms, sedum and scrub stay solid (`foliage.*` slots, grass). Plants
  stay Nanite with `Voxelize` at distance.
- **Texel density.** AG6's check reads AG8's packs too (variants and plants in their own
  frames, exact props, signs; all within reach of the street): props and signs meet 512 px/m
  on all their textured area (a leaf card counts the tile's pixels over its side).
- **Build order** (`assetgen build`): buildings, streets, AG6's signage, AG8's props (with
  the library), then AG6's materials over every part.
- **Previews.** `assetgen materials preview` draws AG8's props and plants (geometry nodes
  instances of the family packs), exact props and signs with their textures and the
  pages; `props_sheet.py --materials` textures the variant sheets.
- **Exporter** (`STAGE2_VERSION` 5): master `M_CgLeaves` (masked, two-sided, the ORM alpha
  as the opacity mask), `M_CgHolo` reads `SignTex`; page materials as AG6's sign materials.
  Test `test_stage2_textured_props_and_signs` (no Unreal).
- **Samples** (3 workers, the props stage with its textures): Vesper Bay 723 variants,
  90,048 instances, 15,448 signs (8,056 meshes; 10,794 faced with page cells, the rest
  neon or channel letters), 2.48 M unique triangles (signs 1.20 M), 49.4 M drawn, 136 MB;
  Greyhook 715 variants, 48,162 instances, 8,183 signs (4,358 meshes), 1.34 M unique
  triangles (signs 0.61 M), 40.4 M drawn, 77 MB. Every check passes in both, texel density
  included. Renders by day and night of Neon Strand and a tree-lined avenue:
  `docs/progress/AG8/textures/`.
- **Goldens** moved on purpose: `golden_props.json` (the packs), `ag6.testport_materials`
  (the props' and signs' materials, the new sets), and `golden_streets.json`'s `all` and
  `ag1.testport_files` (every contribution carries the library's version and hash); every
  street and building pack and the library's pixels are unchanged.

**Seen from below** (a fix after AG3's street close-ups: some awnings showed only their
frames). The canvas was there and opaque, but drawn as a single sheet facing up, and the
stage 2 masters are one-sided (two-sided only for foliage, leaf cards and translucent
ones), so from the street it was a back face; AG8's Blender preview, keeping the glTF
importer's one-sided materials, culled it the same way. Fixed in the meshes:
- `shapes.blk` boxes are closed (a bottom by default: flat and glass awnings, sign boxes,
  lamp heads, kiosk roofs; 3% more triangles in the variants);
- `shapes.sheet` draws a sheet and its underside 4 mm under it (moved straight down unless
  upright, so a corrugation stays closed): corrugated and tiled awnings, the sloped bus
  shelter roof, the kiosk pavilion and container stall roofs, dumpster lids, signal visors,
  scaffolding boards and the market gate's roof;
- the curved bus shelter roof had both layers facing the wrong way (its arc runs the
  other way from the barrel awning's), the cart umbrella's underside faced up, and two lamp
  shades (davit street lights, a wall light) were drawn inside out (profiles top-down).
Tests: every awning variant has a canvas over its whole footprint, seen from below and
above, in an opaque material; rays straight up under every variant meet a front face first
(boats and litter left out). Vesper Bay: 2.57 M unique props triangles (2.48 M before),
every check passing; a close-up in `docs/progress/AG8/textures/`. No exporter change.

**Open.** Plants and signs have no collision (trunk capsules later). Lawns, hedges and green
roofs stay the blockout's green areas. Sign faces are opaque emissive, so only holo-ads are
translucent. Leaf textures are one per clump set, tinted per species; real leaf atlases per
species (and wind) later. The sign packs are the largest files; quantized positions
(`KHR_mesh_quantization`) would halve them. The Unreal check of the textured props: leaves
masked and two-sided, Nanite `Voxelize` still full at distance, sign faces showing their
page cells, holo-ads textured. Mac = x86 waits for the deferred determinism check.

## AG10: layered districts

**Built.** Stage 2's side of citygen's M14: the decks, the buildings on and under them, and
the deck's streets (scope 14.11; AG9's dependency waived, AG9 waits):
- **Deck pieces** (`assetgen/streets/decks.py`, in AG7's street stage, one piece per M14
  id in place of its blockout object, `citygen/blockout.py` `_decks` now among the keys
  `ctx._blockout_keys` reads):
  - **Slab** (`<deck>.slab.<tile>`, the blockout object's own key): the deck's polygon in
    the tile (holes under 2 m2 filled), paved top and soffit; a coffered soffit in the
    planned eras, a ribbed one elsewhere (0.3 by 0.45 m ribs every 3 m on the deck's long
    axis), stopping at the fascia and round the undercity buildings.
  - **Edges**: on the slab's real edges (never a tile's), a fascia with a 0.15 m upstand
    and a 0.45 m drip edge, grime streaks down it and a stained band on the soffit inside
    it. A rail on the upstand: posts every 1.6 m with top, mid and bottom rails, glass
    panels in the wealthy eras. No rail where a building on the deck stands at the edge,
    a ramp or its junction meets it, or a stair or elevator lands.
  - **Soffit lights**: two rows every 8 m over every ground street under the slab, and one
    over each ground junction.
  - **Colonnade**: where the edge passes over a park or plaza, a 0.8 by 0.9 m edge beam
    and slim columns every 7.5 m, off the park's paths, M14's columns, props, plants and
    buildings.
  - **Collar**: a steel collar round a building the slab is cut round (a ground building
    within 0.5 m of it reaching over its soffit; the slab cut back 0.1 m from it).
  - **Columns**: a square pier cap, a round shaft, a flared capital and a drop panel (the
    shaft alone inside an undercity building), a grime band at the foot.
  - **Stairs**: two flights of steps on a sloped soffit with stringers and handrails, the
    half landing on two posts, a top landing across to the slab's edge.
  - **Elevators**: a glazed shaft on a steel frame with bands (a concrete core in the plain
    eras), a cab door at the ground and at the deck facing the street, the shaft's head
    over the deck, a bridge across to the slab's edge.
- **The deck's streets** (`roads.deck_kind`: `slab`, `ramp`): they lie on the slab. Before,
  they were drawn as viaducts, with a box girder 5 cm under the soffit, barriers and
  underside lights. A ramp (`deck_ramp`) is a solid ramp: barriers at the carriageway, a
  2 m walkway at curb height on each side (M14's walkways beside it, their lines put on it
  in `graphs.walkways`), parapets, walls down to the ground and across its raised ends. A
  deck's junction gets a slab of its own only where it reaches past the deck (at a ramp's
  top).
- **Ground** (M13): the slab is measured from the ground the deck stands on, flat where it
  is level (within 5 cm on a 4 m grid). Elsewhere it is in 8 m cells over the finished
  ground, or over the base of a building on or under the deck where one stands, so it
  meets them (`decks.Ref`). Columns, stairs and elevators run from the ground at their
  point to the slab there.
- **Buildings** (`assetgen/buildings/decks.py`): the brief's `deck` record (AG10, only on a
  building on, under, beside or in a slab): the deck, the role (`on`, `under`, `near`
  within 2 m and over its soffit, `through` for one it is cut round), top and soffit over
  the building's pivot, and the slab's plan within 3 m of its box. With it:
  - **Undercity** (`under`): a roof within 1.2 m of the soffit is closed up to it by a
    louvered plenum band (its top meets the soffit); a parapet otherwise stops 0.3 m under
    it; no roof form. The roof's equipment, the types' roof features, masts, kitchen ducts
    and shanty barrels keep under it (`roofs.Clear` takes the soffit as a ceiling). A
    covered street's grime from the ground up and fronts and windows lit (`genome`: wear,
    dirt height, lit ratio).
  - **On a deck**: nothing under the deck's top (the band and doors on the slab already,
    AG3).
- **Checks**, on a city with decks only:
  - `street_decks`: every slab object, column, stair and elevator replaced by a piece with
    a mesh; the lowest thing over a ground street clears M14's 5.5 m; every stair and
    elevator runs from the ground to the deck's top and lands on the slab's edge.
  - `asset_decks`: no vertex of a building's shell, front or parts' boxes where its role
    forbids, within the slab's plan (on: under the top; under: over the soffit; near or
    through: inside the slab). Doors of buildings on a deck on its walkways; no roof item
    or green roof under a slab.
  - `street_coverage` counts the decks.
- **Previews**: `assetgen materials preview --views deck`, the section across the biggest
  deck from the blockout's deck camera: level, 35 mm, a 2.4 to 1 frame shifted up so the
  ground at the cut sits 3 m over its bottom, the near clip on the cut
  (`ag6_preview.section`), the eye lifted by the ground there on a terrain city; custom
  views for the street under the slab (by day and night), the undercity, a light well and
  the deck's own street.

**Samples** (3 workers on the shared Mac, an Unreal import running beside):

| City | Decks | Slab pieces | Columns | Stairs, elevators | Deck triangles | Lights, ribs, colonnade columns | On, under, cut round | Plenums | Doors on the deck | Build |
|---|---|---|---|---|---|---|---|---|---|---|
| Vesper Bay Decks | 1 (Highcrest, 21.9 ha, level) | 8 | 570 | 2, 2 | 95,576 | 1,144, 1,807, 133 | 158, 164, 0 | 86 | 579 of 579 | 3m04s (every tile), 7 s streets |
| Cragmouth with decks (test) | 2 (Ridgeback 12.2 ha on its slope, Hollow 5.0 ha, level) | 14 | 495 | 4, 4 | 128,571 | 545, 194, 19 | 38, 40, 9 | 30 | 255 of 255 | 3m30s (every tile), 9 s streets |

Every check passes in both, `asset_decks` and `street_decks` included; the lowest thing
over a ground street (a light under the ribs) is 7.2 m up. A building whose brief has no
deck record makes the same bytes, so only the deck tiles' packs change (8 of 136 in
Vesper Bay Decks).

**Found on the way**:
- The slab's lights at first followed only the junctions: a polygon-only intersection
  (`geom.inter`) dropped the street lines (now `geom.line_inter`, a test counts them).
- Undercity shanty stacks put water barrels and kitchen ducts through the soffit (their
  own placements, not through `roofs.Clear`).
- On Cragmouth with decks, two shop doors that AG3 moves off a party wall onto a wall at
  the map's edge failed `asset_access` as walled off. Their way to the alley runs along
  their own wall and round its corner. The check now lets a path graze its own building
  (2 cm, `GRAZE_M`); it fails one that crosses it.
- Ridgeback's finished ground falls from 44 to 25 m under its slab. M14 levels a deck's
  district, but the streets' grade lines down the ridge stay on the slope, and the deck's
  streets follow them. Hence the draped slab (no ribs there).

**Exporter**: no code change. Slabs keep their blockout keys, so the manifest's `decks`
still name them. Every deck piece replaces its blockout object and takes its level from
it: the slab, the deck's streets and ramps on level 1 (`cg.level=1`); the columns, stairs
and elevators on the ground. Recorded in `unreal_export.md` ("From AG10"); test
`test_stage2_takes_assetgen_decks`. Not run in Unreal (the coordinating session's call).

**Tests**: `tests/assetgen/test_ag_decks.py` (6, on the small test city with a deck over
Core, `agtools.deck_build`): the pieces and what they replace, every street check, the
slab's parts and the deck's streets on it, spans and ground, the buildings on their side of
the slab, a city without decks untouched. Goldens: `ag1` (`testport_manifest`,
`testport_files`) and `ag6` (`testport_materials`) written again on this Mac, on purpose: one
door in the small test city (`d04.lot.e877n1165.bld`) keeps its model walkway now that its
path may graze its own wall (`GRAZE_M`), so the manifest and
`unreal_contribution.buildings.json` name another walkway; every pack is byte for byte as
before (the small city's 445 files built on main and on AG10: only that door, the reports'
timings and the street stage's code hash differ). The street, props, briefs and sample
goldens are unchanged.

**Asks of citygen**: level all the ground under a deck's slab, the streets' grade lines
included (Ridgeback); a column grid that keeps out of undercity buildings or says it stands
in one; the colonnade's columns in the model (AG10 places its own off the paths); the blockout's
`deck` camera over the ground at the cut on a terrain city (its eye is 12 m over sea level,
inside Ridgeback's hill; AG10's section adds the ground itself).

**Open.**
- One deck level per district (as M14).
- No ribs on a deck whose ground is not level.
- The elevator's head over the deck is the model's 3 m: a cab's overrun, not a machine
  room storey.
- Undercity buildings one floor high stay 4.3 m clear of the soffit (a clean roof, no
  plenum).
- The Unreal check of the deck city (`docs/progress/AG10/unreal/`, after the merge): the
  slabs keep their keys and `cg.level=1`, the columns, stairs and elevators stand on the
  ground, the deck's streets and ramps at level 1, the data assets' `Levels` as
  `graphs.json`; every deck grid point lands on the deck, its walkways, ramps and stairs
  walkable. Fixed there: the deck's slab, stairs and elevators keep every triangle in their
  Nanite fallback (`streets.build.FULL_FALLBACK`, `fallback_full`): complex collision is
  built from it and had lost the rail (a capsule stopped at 33 of 143 edge points, 78
  after), and the Mac editor, which renders without Nanite, drew no soffit lights. Open from
  it: Vesper Bay Decks overruns Nanite's root pages in play on the Mac (50,008 meshes), and
  the undercity's one-storey rows leave empty shell nodes in the packs.
- Mac = x86 waits for the deferred determinism check.

## Fixes after AG10: every check on the nine samples

Full `assetgen build` runs of the nine sample cities on main after M17, M21 and M16 (Saltreach
Free Port, Vesper Bay Pinned and Vesper Bay Stacks had last been built whole at AG2 or AG8,
before most of the checks) failed checks in seven of them. The failures #66's builds found in
those three had gone with M21 (its skybridges keep their corridors clear; the failing door's
building is no longer there), and others had come. Each was fixed in the generator
(`GEN_VERSION` agfix.1) but one, which is the city's and is counted apart:

- **Moved doors in place of ground windows** (`fronts.Band.rehome`): a door that has to
  move off its wall (a party wall, a facade too short) was meant to replace the ground
  windows of the nearest facade with room, but its filter named window openings `window`
  where they are `win`, so a door only fitted between windows. A villa with its entrance on
  a 0.78 m tip of its outline got no door (Pinned, `asset_access`), and a perimeter block's
  shop door went 13 m along its wall, walled off from its walkway (Delta, M21's open item).
  Doors facing a neighbor: Pinned 436 to 323, Saltreach Free Port 379 to 300.
- **No door facing its own wall** (`fronts._faces_own`): a door or shopfront whose way
  straight out meets the building's own walls within 3 m (a crack in a perimeter block's
  outline, 0.5 m wide at its mouth; Nexus City) moves, as one against a neighbor does.
- **Balconies over a turned block or a sky garden** (`shell._hangs`): M21's test of a
  first-floor balcony hanging in the air took the slab's middle only. A stacked block turned
  over the one under it, or a tower over a sky garden's open floor, left a corner 1.8 to
  2.4 m from any mass (Pinned, `asset_envelope`, three towers). It takes every corner now.
- **Mounts on their mass** (`fronts._on_mass`): the plate behind a cable end the model puts
  8 cm under an exo frame's belt, which stands 2.9 m off the tower under it, hung under the
  belt (Stacks, `asset_envelope`). Plates, ties and trellises stay within their mass's
  height.
- **A mast's foot on its roof** (`shell._mast`): a concave arc in a tower's outline pulled
  the middle of its vertices to its edge, and the mast's foot 1.1 m off the roof (Decks).
  Where the foot does not fit there, the mast stands at the middle of the area.
- **Skybridges over a lower roof** (`shell._finish_parts`, `roofs._off_bridges`): on
  Cragmouth three bridges are level with a lower roof of their building (a stacked tower's
  lower block, a pod) and cross 1.2 to 3.4 m of it before the wall they land on. Flush parts
  (mullion caps) at that facade's top and the roof's finish were in their corridors
  (`asset_clearance`). Flush parts now take the corridor's own test (its collars and the
  inside of masses spared), and a flat roof's finish is cut round the corridors over it.
- **Landing doors on simply drawn masses** (`shell._simple_landings`): M21's round,
  twisted, tapered and leaning shafts are drawn simply until AG15, with no facade grammar to
  cut a landing door, so a bridge landing on a round tower had none (Cragmouth,
  `asset_landings`). The facets where it lands take a storefront door from the floor to the
  glass ribbon's head; every facet of the ring is split at its heights, so the mesh stays
  closed.
- **The ground under the base along the walls** (`build.building_asset`, the shell's
  `walls`): a 3.5 m spike in a footprint, which the shell tidies away, still brought the
  ground at its tip (1.25 m under the base) into `grade_low_m`, so `asset_slopes` wanted a
  step where no wall stands (Cragmouth). The ground is taken along the stretches of the
  edges that walls stand on.
- **Quay UVs** (`streets/water._along`): a quay's u was the distance along its line. Round
  the traced island's basins in Pinned, its 15 m paving's mitred outer edge at a sharp
  corner, or at a jog of a few centimeters, ran meters with almost no u, and the streets
  met the texel density on 99.499 % of their area (99.5 % needed). u now runs along each
  edge line's own length (99.79 %).
- **Junction corners** (`streets/walks._onto`): a sidewalk corner cut from the earlier
  ones on the overlay's 1 cm grid kept a vertex 4.4 mm inside an earlier corner's edge, a
  sliver of both (Nexus City's `jn.e383n933`, `street_meshes`). A vertex within 7.5 mm of an
  earlier corner's edge goes.
- **The materials report** was written only when a file of its stage changed; its texel
  check reads the other stages' packs, so a fixed shell or street piece left it saying FAIL.
  It is written when its checks change too.
- **Sky stations out of reach** (`connections._beside`, `asset_roofs`): M5 portals a station
  through its building by the union of the building's masses, so a tube can pass over a
  megabuilding's podium far from its tower: the Crown Loop's station at The Stacks in Vesper
  Bay, Pinned and Stacks, 14.4 m from the tower at the tube's height with the podium roof
  64 m under it (M21's open item in Vesper Bay). With no wall within 6 m at its floor and no
  roof within 3 m under it, nothing of the building can carry a platform: counted apart
  (`stations_out_of_reach`), the city's to change. A station the building could serve still
  fails.

**Samples** (each found by a full build with the fixes before it; then every city built
again on the final code, every check of every stage passing):

| City | Found |
|---|---|
| Saltreach Free Port | nothing |
| Vesper Bay Pinned | balconies (3 towers), the villa's door, the station, the quays' texel density |
| Vesper Bay Stacks | the mount under a belt |
| Vesper Bay | the station (counted apart) |
| Delta Megacity | nothing (the perimeter block's door, fixed with `rehome`) |
| Nexus City | the door in a crack, the junction's corners |
| Greyhook | nothing |
| Cragmouth | three bridges over a lower roof, the round tower's landing, the spike |
| Vesper Bay Decks | the mast |

On the final code (4 workers on the shared Mac, 1.5 to 3 min a city; landing doors of the
skybridge ends, the rest counted apart as at the ground, off a floor line or in a portal):

| City | Buildings | Doors (facing a neighbor) | Landing doors | Stations out of reach | Streets at texel density |
|---|---|---|---|---|---|
| Saltreach Free Port | 3,186 | 11,788 (300) | 287 of 290 | 0 | 99.84 % |
| Vesper Bay Pinned | 6,766 | 21,293 (323) | 462 of 470 | 1 | 99.79 % |
| Vesper Bay Stacks | 6,620 | 20,653 (357) | 445 of 450 | 1 | 99.78 % |
| Vesper Bay | 5,809 | 19,952 (368) | 467 of 470 | 1 | 99.84 % |
| Delta Megacity | 5,516 | 21,131 (418) | 567 of 574 | 0 | 99.76 % |
| Nexus City | 6,553 | 23,123 (415) | 450 of 454 | 0 | 99.83 % |
| Greyhook | 2,617 | 10,265 (66) | 309 of 310 | 0 | 99.86 % |
| Cragmouth | 7,058 | 24,638 (363) | 455 of 470 | 0 | 99.80 % |
| Vesper Bay Decks | 5,962 | 21,756 (328) | 507 of 510 | 0 | 99.83 % |

Previews of the fixed spots: [`docs/progress/agfix/`](progress/agfix).

**Goldens** written again on this Mac: `ag1` (the small city's manifest and files, the Vesper
Bay buildings' GLBs) and `ag6` (the small city's materials), since every pack carries
`GEN_VERSION`; the street packs' (the small city, Vesper Bay and three of its six named
tiles: their quays and junction corners); and the props golden, stale since M17, M21 and M16
moved the small city (main gives the same digest, and nothing here changes the props).

**Tests**: `tests/assetgen` and `tests/test_unreal.py` (the Unreal launches deselected): 190
passed and 2 failed, the props golden (since written again) and Nexus City's sample briefs
(`test_sample_briefs_golden[nexus_city]`, which fails on main too, below); new
`test_ag_fixes.py` (4): a moved door in place of ground windows, a corner snapped onto an
earlier one, quay UVs round a sharp corner, a station counted apart.

**Asks of citygen**:
- Portal a sky station only through a building whose tower the tube passes through, or
  within 6 m of, at its height (the Crown Loop's station at The Stacks).
- Nexus City's junction `jn.e383n933`: its polygon has a 29.7 m2 hole inside highway
  `rs.e566n892`'s carriageway (unpaved in the assets), and two of its legs make a bowtie
  corner, which puts a sidewalk corner in the carriageway.
- Footprints with a spike (Cragmouth `d03.lot.w434n813.bld`, 3.5 m out and back) or a crack
  (Nexus City `d06.lot.e1045s82.bld`, 7.5 m deep, 0.5 m at its mouth).
- Skybridges level with a lower roof of the building they land on (Cragmouth): end them at
  the roof's edge, or keep their deck clear of the roof.
- Open decks that end several meters short of the wall they land on (Cragmouth, up to 27 m;
  6.5 m from a round tower, M21's shaft inside the box the deck was laid to).
- Pinned's traced Corporate Core door `d01.pin.path.w1427s613.door.e0` faces a 1.2 m court
  between two traced buildings (counted apart as facing a neighbor).
- Nexus City built from main on this Mac is not citygen's golden model (`a6ddd8fe...` in
  `tests/data/golden_hashes.json`, `f74f4ffd...` here, twice; the same tries, layout salt 1,
  and a report the same as the committed one but for its timings), so assetgen's sample
  briefs golden for it fails.

## AG13: ground cover and grass

**Built.** Stage 2's side of citygen's M16 for the open land (scope 14.14; decision 13.9
taken as (a)), in `assetgen/ground/`:
- **AG6's sets** (`materials/library.GROUND_SETS`, generators at the end of `surfaces.py`):
  `ground_lawn` (mown blades, faint stripes, clover, thatch, bare spots), `ground_meadow`
  (long grass in swirling clumps, straw, seed heads, soil between), `ground_wild` (the
  meadow gone dry, for wasteland), `ground_dirt` (clods, pebbles, roots, cracks, trodden
  patches), `ground_mud` (ruts, smears, puddles with low roughness), `ground_gravel`
  (stones of two sizes over dust, oil), `ground_sand` (grain, ripples, shell bits, dents),
  `ground_moss` (cushions) and `ground_rubble` (broken concrete and brick on dirt); 2 m
  tiles at 512 px/m (gravel and moss 1 m). Paving needed no new set: M16's paving and
  overgrown paving take AG7's paving sets by what they pave (a plaza's granite, a market's
  or court's cobbles, a promenade's tiles, a podium's concrete tiles, a yard's slabs, a
  megasite's cast concrete or pads). The library grows to 134 sets, about 1 GB cooked.
- **Surfaces** (`kinds.py`): per cover kind a base, a worn and a shade set and blend weights
  (lawn: lawn, dirt, moss; marsh: meadow tinted dark, mud, moss; wasteland: wild, dirt,
  rubble; gravel: gravel, dirt, moss; and so on), a lawn's green as a tint over the set's
  vegetation.
- **Per tile** (`gather.py`, `tile.py`; a job holds every input of its 256 m tile and its
  hash decides whether the tile is made again):
  - **Mask** (`ground/masks/<tile>.png`, 512 px, a pixel per 0.5 m, row 0 the south edge):
    R wear (each desire line its own wear across its width, falling to 0 a meter past it;
    under it the piece's wear at 0.35), G shade (M16's 4 m raster bilinear, tree crowns 0.55
    to 0.8, 1 under a deck: finer than M16's per-piece mean, its open item), B edge (one to
    three pixels in from where the surface changes), A moisture (1 at the water, 0 from
    60 m, on a 2 m grid).
  - **Ground mesh** (`ground/tiles/<tile>.glb`): every piece clipped to the tile on the 1 cm
    grid, triangulated exactly on its millimeters, 0.1 m over the ground as the blockout's
    flats were; on M13's terrain cut by its 4 m cells, each vertex and normal on the ground
    grid, and a triangle steeper than about 35 degrees (the steps of the retaining walls,
    the cliff) box mapped on its own vertices, since plan UVs stretch there (the texel
    density check found it on Cragmouth); a part ear clipping refuses (a hole touching its
    outer ring at a vertex: one in Nexus City) takes GEOS's constrained Delaunay triangles
    on the same vertices. A primitive per surface and tile: the mask is per tile, so is the
    material.
  - **Grass** (`ground/grass/<tile>.json`): a candidate per mask pixel inside a
    grass-bearing piece (not under a deck), jittered in it and kept by splitmix64 hashes of
    its world cell (so a tile's grass does not depend on how the city is cut into jobs) with
    probability $D\,a\,(1-w)^2 f_s (1 + 0.6 m) f_g k_t$ (`kinds.py`: $D$ from 0.04 per m2
    on sand to 1.8 in planted beds; fewer in deep shade; more near water; half on ground
    over 30 degrees, none over 40; $k_t$ the tile's cap). The clump kind from the piece's
    mix, leaning to ferns in deep shade and under crowns, reeds on wet ground, weeds where
    neglected; variant, yaw and scale by hash. A clump stands only where its footprint (its
    kind's radius times its scale) lies in grass-bearing land clear of desire lines, decks,
    trunks, and the right of way, buildings, solid structures and water the check tests
    (`citygen.cover.Ctx`, near the tile), so the clearance holds whatever the pieces'
    topology (two lot yards meeting at a building's corner, a median lawn a few millimeters
    from a lot across a road's edge, a building's 3 mm spike: each let a clump through
    before).
- **Verges**: M6's median lawns, which the blockout drew flat over the road and nothing
  replaced: on AG7's lawn island top (avenues, streets and service roads with a median of
  2 m, not in the industrial and aerospace eras) grass only, at the top; on a highway's
  median a lawn strip 3 cm over the asphalt with grass clear of the barrier; under AG7's
  concrete island top nothing.
- **Clumps** (`clumps.py`, `ground/clumps.glb`): lawn (32 to 42 blades), clover (trefoils,
  white heads), flowers (stems, leaves, five or six petal heads over a tuft; a family per
  district palette: its era's palette from `assetgen/presets.py` pushed to petal colors,
  greys left out), meadow and meadow_dry (40 to 52 blades over straw, seed stalks), reeds
  (plumes), cattails (sword leaves, brown heads), weeds (rosettes, a seed stalk), fern
  (arching fronds, paired pinnae), and AG8's scrub and sedum (`props.trees` at 0.5 and 0.34
  scale): AG8's ground plants folded in as clump kinds. M6's own scrub and sedum
  placements stay AG8's instances (seen from far; the grass fades at 100 m). 3 or 4
  variants each, 60 to 366 triangles, COLOR_0 for the grass master (height share, tone,
  dryness), normals leaning up.
- **Checks** (`checks.py`, `ground_report.json/.txt`): `ground_coverage`,
  `ground_grass_clear` (on the model's own geometry on the 1 cm grid), `ground_meshes`,
  `ground_budgets`. `ground/preview.png`: the city from above at 2 m a pixel and the tile
  with the most clumps at 0.25 m.
- **Budgets** (decision 13.9 (a)): at most 40,000 clumps a tile (the kept clumps scaled up
  by the cap's inverse square root, at most 1.5; a tile over it by chance drops the clumps
  kept by the least margin), 3 million a city, 400 triangles a clump variant, 60,000 for all
  of a city's variants, 250,000 ground triangles a tile and 12 million a city, 12 million
  instanced triangles a tile (Unreal draws about half a tile's within the fade radius).
- **Unreal** (`docs/unreal_export.md`, AG13): `unreal_contribution.ground.json`; a ground
  actor per tile replacing its tile's ground cover and median lawn objects, a drop for an
  object whose tile draws none of its pieces; the grass as instanced parts whose transforms
  stay in their tile's file (`xforms_file`), not Nanite, no collision, no shadow, culled at
  60 to 100 m, out of the HLODs; `M_CgGround` and `M_CgGrass` (sway by world position
  offset times `MPC_CityGen`'s new `Wind`, dithered with the instance fade). Not run in
  Unreal (the coordinating session's call).
- **Blender**: `assetgen materials preview` draws the ground tiles with the ground material
  (`ag6_materials.ground`, node for node the master's blend) and the clumps within 140 m of
  a street view's eye through AG8's geometry-nodes instancer (`grass`).

**Samples** (Windows PC, 3 workers, on M16's builds of main at 280eb35, with main's fixes
after AG10 merged in: the six samples' full `assetgen build` passes every check, buildings,
streets, props, ground and materials; before that merge Delta's `asset_access` door, Nexus
City's `asset_access` and `street_meshes` and Greyhook's `asset_envelope` failed with
main's own code as well):

| City | Pieces | Tiles | Clumps | Most in a tile | Tiles at the cap | Instanced triangles, most in a tile | Ground triangles (most in a tile) | Clump variants (triangles) | MB | s |
|---|---|---|---|---|---|---|---|---|---|---|
| Vesper Bay | 4486 | 160 | 1,823,161 | 40,000 | 11 | 7,057,657 | 61,744 (1,498) | 61 (10,796) | 89 | 44 |
| Delta Megacity | 4780 | 145 | 1,012,038 | 40,000 | 9 | 7,082,152 | 65,852 (1,141) | 61 (10,796) | 55 | 36 |
| Saltreach Free Port | 2627 | 158 | 2,283,363 | 40,000 | 26 | 7,966,535 | 36,475 (1,346) | 55 (9,732) | 105 | 44 |
| Nexus City | 5520 | 173 | 1,374,336 | 39,840 | 8 | 7,015,648 | 72,245 (1,135) | 67 (11,860) | 73 | 38 |
| Greyhook | 2574 | 151 | 1,095,227 | 37,874 | 0 | 4,483,236 | 44,659 (1,008) | 55 (9,732) | 56 | 34 |
| Cragmouth | 5381 | 129 | 1,189,678 | 40,000 | 3 | 9,382,475 | 491,923 (8,506) | 58 (10,264) | 100 | 62 |
| Vesper Bay Decks | 4258 | 160 | 1,676,080 | 40,000 | 11 | 7,057,657 | 58,556 (1,337) | 61 (10,796) | 83 | 45 |

A regeneration: Vesper Bay's Old Town (M16's regenerated model over the same base) made 27
of its 160 tiles again, every one within 55 m of the district (whose pieces meet 26 tiles);
the rest kept byte for byte.

**Open.**
- Not run in Unreal: the masters' graphs, `set_cull_distances`, the dither on the fade and
  leaving the grass out of the HLODs are written to the engine's Python API but untested
  (the coordinating session's call on a check). A grass runtime grid of its own (World
  Partition loading the grass nearer than the city) would cut memory further.
- Grass instances carry no per-instance color (a flower's color is its family's); stage 3
  drives `Wind` and seasons.
- The ground on M13's terrain follows the bilinear ground grid as the blockout's heightfield
  does, ramps over the retaining walls' steps included (box mapped, no grass on them).
- Deck columns standing on a lawn are not cut out of it (no grass under a deck anyway).
- Mac = x86 waits for the deferred determinism check.

## AG12: water

**Built.** Stage 2's water from citygen's M16 (scope 14.13; decision 13.10 taken as (a)):
every water body's surface, bed and banks, `assetgen water BUILD` (also a stage of
`assetgen build`, after the streets; `--no-water` skips it), in `assetgen/water/`:
- **Pieces** (`pieces.py`), each made from its own inputs and kept by hash as AG7's:
  - a **body piece** per water body and 256 m tile (`<body>@<tile>`): the body's own water
    (its polygon less the bodies before it in M16's order, the order `Beds.body_at` takes,
    so no two overlap) in the tile, with the body's depth, profile, material and flow, its
    level, its banks within reach of the tile, the edges it shares with other water, the
    bridge piers there and the sea's exposure raster near it; it makes the bed
    (`<body>.bed.<tile>`) and the surface (`<body>.water.<tile>`);
  - a **bank piece** per bank AG12 draws (natural bank, beach, marsh edge, riprap, road
    embankment, and canal walls along rivers and the sea): AG7 keeps the quays and the
    waterways' canal walls;
  - the **drop**: the blockout's water objects no piece takes the place of (sea sheets of
    tiles with no sea, the quay and canal wall bands AG7 draws).
- **Fields** (`fields.py`, from a piece's inputs alone):
  - **depth**: M16's `Beds.depth_many` exactly (its nearest bank and ties, on the body's
    banks within reach; a test compares them at random points);
  - **bottom**, the depth AG12 draws: M16's bed raised to every sloped bank's slope carried
    on under the water (`bottom`: all of them within reach, not only the nearest; where a
    slope meets a wall, or a beach meets riprap, the nearer bank's bed stepped 3 m down
    under the other's waterline), at a wall's toe up to its face (M16's bed begins the
    wall's thickness out), never within 5 cm of the surface;
  - **level**: a flat city's `surface_m` (-1.5), else M13's (a river's along its
    centerline);
  - **current**: along the body's flow line, the sea's tide along its nearest shore, times
    the square root of the depth over the deepest there (slower over shallows);
  - **foam**: at a wall's face, a sloped bank's waterline (wide on a beach, faint by a marsh)
    and round AG7's bridge piers;
  - **waves** (the sea): M16's exposure (open 1, sheltered 0.5, harbor 0.15) on a 16 m raster
    blurred over 80 m, nothing at the waterline and full 20 m out.
- **Meshes** (`grid.py`, `makers.py`): a region on a square lattice, the cells inside it two
  triangles each on its points, the edge cells clipped on the millimeter grid and
  triangulated exactly (a piece the ear clipper cannot take whole, a hole touching its
  outline, split in halves), vertices shared by position, so each sheet is watertight.
  - **Bed** (Nanite, complex collision): 8 m on the sea, else 4 m; it leaves out every sloped
    bank's dry strip (the line buffered `width` over the water; a ring round an island by
    its polygon's offsets), so bank and bed meet along the waterline; a slot by M16's
    material (`bed.mud`, `silt`, `sand`, `gravel`, `stone`), the underwater zone of a bank by
    the bank's (riprap and road embankment stone, beach sand, marsh mud); a steep triangle
    (a step) on vertices of its own with UV0 on its vertical plane; skirts 13 m down along
    the edges a body shares with other water, facing out, so a step between two beds is
    closed from the shallower side; UV1.x the depth (caustics). On a terrain city the bed
    lies 0.1 m over M13's ground grid (which carries M16's beds too), never within 5 cm of
    the surface.
  - **Surface** (non-Nanite, no collision): LOD chains on the sea's 2, 4, 8 and 16 m
    lattices and inland 4, 8 and 16 m (screen sizes 1, 0.4, 0.15, 0.05); UV0 the plan in
    meters, UV1 the current, COLOR_0 foam, depth over 12 m, wave weight.
  - **Banks**: the dry strip on a 2 m lattice, each point at the ground at the line's nearest
    point falling to the level at `width` (the bed's slope); riprap stones on it from the line
    to the toe (six stone meshes in `water/parts.glb`, instanced, jittered and turned by a
    hash of the bank and cell); stone walls with a coping along rivers and the sea, 0.5 m
    into the bed.
- **AG7** (`streets/ctx.py`, `water.py`, `structures.py`): `Ground.water_level` is M16's
  surface on a flat city (`WATER_DEFAULT` -0.9 only for a model without M16); quay and canal
  walls reach M16's toe and 0.5 m into the bed (`notes.foot`), the quay stairs down to the
  new surface; canal walls follow the waterway's `canal_wall` banks (they ran round the
  whole polygon, a dam across each canal's mouth into other water); bridge piers and arch
  and pylon footings stand 0.5 m into M16's bed (`inputs.bed`, sampled along the bridge),
  their footprints in `notes.piers` for AG12's foam.
- **AG8** (`props/gather.py`): a boat floats on M16's water (its waterline at the body's
  surface; it stood at the ground, 1.5 m over the water).
- **AG6**: sets `bed_mud`, `bed_silt`, `bed_sand`, `bed_gravel`, `bed_stone` (under water,
  the upper band's density), `bank_soil`, `bank_rubble`, `bank_rock` (`library.WATER_SETS`;
  generators `sediment`, `water_rubble`, `water_soil` in `materials/water_surfaces.py`:
  deposits, worm casts, ripple marks, pebbles, shell grit; packed stones; crumbly soil with
  roots and grass tufts); the `water` atlas (8 m: ripple normals, foam lace at two scales and bubbles, two
  caustic networks and their glow); `catalog.WATER`, per water kind (sea, river, canal,
  ornamental, marsh; a body along marshes for 40% of its banks is marsh water): Single
  Layer Water's scattering and absorption, shallow and deep colors, clarity, flow, foam,
  swell height and length; `WATER_SLOT` for the beds, banks, walls and stones; masters
  `water` and `bed`; the texel check reads the water packs (beds at the upper density).
- **Checks** (`checks.py`, the packs read back against the model):
  - `water_coverage`: each body's own water covered by its first surface LOD, and by its
    beds with its sloped banks' dry strips (within 0.2%); every bank drawn, every quay and
    waterway canal wall by AG7;
  - `water_levels`: every surface vertex of every LOD at its level (1 cm); sampled bed
    vertices at AG12's bottom from the model's own banks (2 cm), never deeper than M16's bed
    (the share exactly on it reported);
  - `water_gaps`: each sloped bank's waterline on the bed under it (at most 12 cm over it),
    every wall foot (AG12's and AG7's quays and canal walls) in the bed, every shared edge
    skirted;
  - `water_meshes`, `water_budgets` (400,000 triangles and 60,000 stones a tile, 9 million
    triangles a city), `water_replaces` (every blockout water object replaced or dropped).
  - `water_report.txt`; `water/preview.png` (`preview.py`: the beds by depth, the banks by
    kind, insets with the foam, the current and the stones).
- **Unreal exporter** (`docs/unreal_export.md`, AG12): `unreal_contribution.water.json`;
  `M_CgWater` (Single Layer Water: the kind's scattering and absorption, ripples along the
  current in a flow map's two phases, foam from the vertex mask and the shallows drawn by
  Opacity, the sea's swell as four Gerstner waves by world position offset faded out from 150
  to 350 m), `M_CgBed` (caustics as emission under the water, fading with depth and by
  night), the water packs imported with their vertex colors and full-precision UVs and no
  lightmap UVs, a post-process volume beside each M16 swim box (`underwater.<water>.<tile>.<k>`:
  the kind's tint, saturation, vignette, fog); `STAGE2_VERSION` 7.
- **Blender**: `ag6_materials.water` (refractive, the color by depth and clarity, ripples at
  two scales, the swell as a bump, the foam over the lace as a matte surface) and `caustics`;
  `assetgen materials preview --views water`: `water_canal` (along the straightest stretch of
  the longest quayed canal from 2.6 m over the water), `water_bank` (a river's longest
  natural or riprap bank from over the water beside it), `water_harbor` (the biggest basin from
  above); AG12's water in every textured view near it.

**Samples** (M16's, M21's and M18's models, main at f27543e, built by the M18 session; AG7's
streets, then the water, 2 workers, the Windows PC; triangles: the surfaces' first LOD, the beds
and the banks):

| City | Water bodies (kinds) | km2 | Tiles | Surface | Beds | Banks | Triangles | Most in a tile | Stones | MB | Seconds |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Vesper Bay | 10 (sea 3, river 1, marsh 2, canal 4) | 3.56 | 114 | 1,572,582 | 161,783 | 134,582 | 1,868,947 | 50,005 | 45,178 | 69.9 | 32 |
| Delta Megacity | 13 (sea 3, river 2, marsh 1, canal 7) | 4.51 | 136 | 1,956,126 | 220,762 | 106,160 | 2,283,048 | 35,013 | 27,797 | 85.7 | 37 |
| Saltreach Free Port | 12 (sea 4, river 5, canal 3) | 4.90 | 145 | 2,428,997 | 169,275 | 89,356 | 2,687,628 | 45,387 | 28,196 | 101.7 | 51 |
| Nexus City | 18 (sea 5, river 2, marsh 2, canal 9) | 3.16 | 111 | 1,282,137 | 180,343 | 113,294 | 1,575,774 | 37,568 | 21,483 | 59.2 | 37 |
| Greyhook | 6 (sea 3, river 1, canal 2) | 7.24 | 195 | 3,541,060 | 254,845 | 90,290 | 3,886,195 | 41,481 | 48,496 | 146.7 | 83 |
| Cragmouth (terrain) | 8 (sea 4, river 2, canal 2) | 3.03 | 72 | 1,456,281 | 113,790 | 39,926 | 1,609,997 | 34,816 | 34,044 | 60.6 | 27 |

The surfaces' coarser LODs add a quarter again (Vesper Bay 398,598, 103,215 and 24,844
triangles). Every water check and every street check passes in all six; 76 to 94% of the
bed vertices lie exactly on M16's bed, the rest on a bank's slope carried on over it.
M18's models move the water little (its embankments and crossings change some banks and
the bridge piers' foam).

Before M18 (M16's models, main at 280eb35, with the fixes after AG10 and AG13 merged in), a
full `assetgen build` of the six passed every check of every stage (buildings, streets,
water, props, AG13's ground, materials; AG6's texel check with the water packs in it), and
before the fixes after AG10 were merged in, the same checks failed as main's build of the
same models. Merging AG13 moved no water byte. AG13's surface generators `soil` and
`rubble` took the names AG12's banks and stony beds had used (`surfaces.make` looks AG13's
up first), so AG12's are `water_soil` and `water_rubble`.

**Regeneration** (on M16's models): M16's Old Town regeneration of Vesper Bay: 22 banks
changed, all in Old Town; 37 water pieces changed (those 22 banks and 15 body pieces,
every one within reach of a changed bank); 14 of 114 tiles made again, 9 written (the rest
the same bytes), every water check passing.

**Found on the way**:
- AG7 drew canal walls round a waterway's whole polygon, so each canal's mouth into a river
  or the sea had a stone dam across it (47 to 143 m per waterway in Vesper Bay and Delta);
  its quay walls stopped 3 m under the water over 10.5 m deep basins, and bridge piers 4 m
  under it over a 12 m deep sea.
- M16's bed steps from nothing to the toe at a bank's waterline and from one bank's profile
  to another's where the nearest bank changes: a gap of up to 3 m under a natural bank
  where it met a wall. AG12's bed carries every sloped bank's slope on under the water.
- A bank round a whole island (Saltreach's beach, 3.2 km) made a strip polygon of the whole
  island (758,000 m2 of sand at the water's level), and GEOS's one-sided buffer of a closed
  line took the land side: a ring's strip is its polygon's offset.
- Moored boats stood at the ground, 1.5 m over M16's water (AG8 now floats them).

**Exporter**: the third layer-2 part, recorded in `unreal_export.md` (AG12); tests without
Unreal (`test_exporter_takes_the_water`: the stage 2 LOD chains, masters and the underwater
volumes per swim box). Not run in Unreal (the coordinating session's call).

**Tests**: `tests/assetgen/test_ag_water.py` (11: the small test city's water with every
check, the fields against M16, kept by hash, the same bytes on one or three workers and
another hash seed, a regenerated district's water only near its changed banks, the
contribution against the packs, the exporter's stage 2, AG7's walls in the bed and canal
mouths open, the mesher on a hole touching its outline, the small city's and Vesper Bay's
goldens, `tests/assetgen/data/golden_water.json` by `tests/assetgen/water_goldens.py`).
Tests that the water changes: the exporter's stage 2 (`test_stage2_from_assetgen`: the
underwater volumes are new actors), M13's lift of props
(`test_m13_lifts_placements_by_base_or_ground`: boats float on the water) and the stub
model of the streets' ground test (its water bodies). On the code with M18 merged in,
`tests/assetgen` and `tests/test_unreal.py` on this PC: 218 passed, 2 skipped, 1 failed, the
props golden (it fails on Windows, and AG8's boats move it). Earlier, the whole suite after
merging the fixes after AG10: 782 passed, 4 skipped, 2 failed, both known to fail on Windows
(the props golden and `test_progress`'s pipe test).
Goldens written again on this PC on the code with M18 merged in, on purpose: the water's
(the small city and Vesper Bay on M18's models), the streets' (AG7's walls, piers and canal
walls on M16's water; the library's hash in the contribution) and assetgen's `ag1`
`testport_files` and `ag6` `testport_materials` (the contributions carry the library's
hash, which AG12's sets and atlas change; materials.json gains the water); AG13's ground
golden, the building manifest and packs, briefs and the sample goldens are main's. The
props golden stays main's (AG8's boats move it, so it needs writing again on the Mac).

**Open.**
- Not run in Unreal: `M_CgWater` is written against UE 5.8's Python names for the Single
  Layer Water output node and the Interchange mesh options (logged and skipped where an
  engine lacks one, an opaque water as fallback); the coordinating session decides on a
  check.
- Depth foam comes from the vertex depth (shallows under 0.6 m), not the scene depth.
- The previews' swell is a bump of two wave bands, not the master's displaced Gerstner
  waves; the master's wave normals take the tangent frame of UV0 (x east, y north).
- On a terrain city the bed lies 0.1 m over M13's ground grid, which keeps M16's beds too;
  the grid could leave the water out once AG12's beds are the bed.
- M16's exposure zones are 32 m cells (blurred here over 80 m); a sea channel has no
  exposure of its own (no swell inland).
- Marsh edges have mud, not reeds (AG13's cover); quay railings and the props on quays are
  M20's (M16's PR).
- Stage 3: wind, rain and fog on the water, the underwater look beyond a tinted volume;
  stage 4: boats moving with buoyancy and wakes, ferries.
- Mac = x86 waits for the deferred determinism check.

## AG14: fit and finish

**Built.** The stage 2 side of the first run-through (`docs/run_through_1.md`) for M17 to
M21, and two checks on the meshes themselves (scope 14.15). Tests:
`tests/assetgen/test_ag_fit.py`.

- **Fit checks** (`assetgen/fit/`; `assetgen fit BUILD`, also the last stage of
  `assetgen build`, `--no-fit` skips it, as do `--no-streets` and `--no-props`, whose packs it reads; `BUILD/assets/fit_report.json` and `.txt`, written
  only when their bytes change). The packs are read back in world space (`glb.py`: node
  hierarchies, rotations, quantized positions, GPU instancing), the faces of every pack that
  face up filed in a plan index of 2 m cells (`index.py`).
  - `asset_grounded`: every standing prop and plant (not the ones on a wall, hung or
    afloat), every roof item and dunnage frame (AG4's roof parts), and every road, transit
    and deck column, pylon and frame leg rests on a surface under it within 2 cm: five
    points of its feet (its mesh's lowest vertices: their box's middle and its corners 10%
    in), three of them within 2 cm over the highest surface no more than 0.6 m over them (a
    foot set in gravel, a lawn, a sidewalk or a bed rests; a dunnage frame may stand through
    the form its whole height). Surfaces are the street, ground, water bed, building shell
    and front and skybridge packs, the dunnage frames' tops, and the blockout's land (0 on a
    flat city, M13's ground on a terrain city; none over the water), never the thing itself.
    With it, the junction seams: every vertex of a road's carriageway on the outline of a
    junction at one of its ends, near where its centerline first leaves that junction,
    within 2 cm of the junction piece's surface there.
  - `asset_clash`: a road or junction's carriageway, deck or embankment in a building mass
    (10 cm in); a building's shell, front or instanced part more than 0.3 m past its masses
    over a carriageway under 4.5 m; the deck tops of two bridge or raised road pieces within
    0.3 m over more than 2 m²; a guideway, tube, beam or column in a mass outside the
    building's portal band for its line; a track in a station platform.
  - What fails and what is reported (as `asset_access` reports what is not assetgen's):
    `asset_grounded` fails on a roof item, dunnage frame or street piece off its surface
    and on a junction step over 0.15 m; props and plants (they stand at the model's
    heights, M20's `prop_support`) and smaller steps are listed only. `asset_clash` fails on
    every clash.
- **Junctions** (AG7 `junction` 3, `road` 2): the two ends of a leg's cut edge at the leg's
  height (M18's curb starts a few centimeters off a skewed cut's corner); a road ends on its
  junction's cut edge where that edge is within 1 m of its carriageway's edges (it was cut
  square across and met the junction's surface between two of its vertices); a leg's square
  corners inserted on the outline (or setting a vertex there); a junction M18 left without a
  surface whose legs AG7 sees at other heights anchored to them, the curb between running
  evenly (it was an inverse-distance blend that missed every leg's height); every outline
  vertex on a leg's cut, within its half width across the leg and 1 m along it, at the
  leg's height (`_cut_run`: on a steep terrain junction M18's curb took the next leg's
  height 15 cm past a carriageway's corner, a 0.76 m step at Cragmouth's `jn.w765s203`).
- **M19's supports** (`transit_column` 2, `transit_beam` 2): frame and cantilever legs flat
  under their beam, haunched cap beams (full depth over the legs, 0.7 between), cantilever
  arms tapering to 0.45 at the tip, piers on footings with chamfered tops down into M16's
  bed, sky tube masts as cable-stayed pairs: a crosshead under the tube, two tapering legs to
  the mast top, a tie, four stays to anchor blocks on the tube's crown. Road columns standing
  in the water on footings too (`column` 2).
- **Bridges drawn once** (`bridge` 2): a bridge whose model names no segment (a junction
  splits its span) finds the raised segments along its line (`structures._carriers`) and
  draws no deck of its own; it drew a 14 m deck over the road pieces' own. A steel
  footbridge's edge beam stands outside the road's girder.
- **Embankments** (M18): the deck's girder only between them (`roads._spans`), the fill's
  faces across where the girder goes on; the fill's walls no longer share a plane with it.
- **Roof equipment**: on the roof the shell built, which articulation may have taken lower
  than the model's mass top (a halo crown's open roof, a stepped tier: `roofs._top_of`),
  pulled onto its own roof where its point fell off it (`_pull_in`), seated on a form's top
  under its middle (`_seat`; on a mansard's slope moved onto its flat top, `_onto_top`), on
  dunnage reaching the form under the frame's own corners, the frame moved with its item
  onto the form where it would pass the roof's edge, its legs set 3 cm into the roof (a
  sloped face is drawn up to 3 cm under the points measured on it), an antenna's frame as
  wide as its arms and dishes and never narrower than it; a mansard's surface measured in from its
  eave ring's nearest edge (a concave ring's notch made the old measure zero over its top).
- **Curved walls** (M21's arcs): a mass edge that is a chord of one of its mass's arcs (or of
  a ring offset from it; `shell.arc_of`) is drawn with the curve's normal on every plane
  facing its way (`meshbuf.Buf.arc`, `_arc_normals`: radial in plan, the vertices where they
  were), smooth across the chords, and glazed joint to joint a floor (a chord of 0.9 to 2.8
  m had no room for a window: round towers were blank), mullions at the joints.
- **Headroom over the lanes**: the brief gives every edge of a mass near the ground the
  nearest lane in front of it (`lane_m`: a carriageway at grade or a junction; `lane_s` the
  stretch within 2 m of it; `lane_z_m` how high those lanes run over the building's base;
  `brief.lane_gaps`, `BRIEF_VERSION` 3). Nothing that leaves a wall reaches it under 4.6 m
  over it (`parts.ROAD_CLEAR`): balconies, canopies and the facade's reaching parts by
  `Facade.room` and `_low`, strips and eaves by `_edge_ok`, fire escapes (landings and drop
  ladders), ducts and cameras by their own rules, canopies stopping short of an inside
  corner; no eave beside an edge (its own or a lower mass's in plan) whose lane is within
  1.2 m under the headroom; every reaching part of a building with a lane anywhere tested
  against the rule before it is placed (`PartSet.guard`); the envelope check counts what
  does (`over_road`). Fire escapes, ducts, cameras and the lowest reaching parts keep the
  headroom over the building's highest lane, and on a slope 0.6 m more (`rise_of`,
  `SLOPE_SLACK`: a 12% street climbs past where the brief measured it); strips over the
  highest lane too; a shanty's lean-to sheet has no eave over a lane; a structural member
  low near a lane stays within 0.25 m of the masses' plan. Shanty stacks' and other
  masses M3 overhangs a road with are the model's.

**Numbers** (the samples built on main with the park paths fix, main's assetgen against
AG14's; the fit checks on both; `docs/progress/AG14/README.md`): things not resting on a
surface, Delta Megacity 108 to 6, Vesper Bay 80 to 2, Cragmouth 564 to 535, Vesper Bay
Decks 88 to 3 (no roof item, dunnage frame or street piece among them: props and plants at
the model's heights); roads with a junction step over 2 cm 7 to 1, 5 to 2, 15 to 8, 3 to 2
(the largest 0.125 m); clashes 653, 910, 1235 and 981 to 0. The fit checks pass on all
four; Cragmouth (`asset_mounts`, `asset_access`) and Vesper Bay Decks (`asset_envelope`,
one building) fail on main's model as before AG14.

**Open**: trash cans at raised junction corners AG7 leaves without a pad; Cragmouth's quay
railings and slope shrubs at the model's heights (M16 and M20 on terrain); steps of 0.10 to
0.13 m (Vesper Bay's level 1 junction, two steep Cragmouth junctions);
curved facades proper (AG15); Mac = x86 (deferred); `tests/assetgen/data/golden_props.json`
is written on the Mac.

## AG15: cyberpunk facades and night

**Built.** The stage 2 side of the first run-through's look (`docs/run_through_1.md`:
buildings alike and lit alike, streets black at night), scope 14.16. Tests:
`tests/assetgen/test_ag_night.py`.

- **Facades that are not rows of rectangles** (`assetgen/buildings/skins.py`):
  - Seven systems (`systems.AG15_SYSTEMS`): `led_grid` (curtain wall with LED-strip
    mullions on every bay line), `hex_skin` (a honeycomb panel over every pane),
    `folded_glass` (a V of glass out of the wall per bay, its apex off center on a grouped
    rhythm), `mesh_screen` (perforated mesh screens on brackets over alternate floors),
    `media_facade` (ribbon glazing and a media screen over a block of floors on the widest
    street facade), `diagonal_glazing` (diagonal mullions over every cell, alternating so
    they read as a diamond lattice) and `slit_panel` (panels with two to four slits a bay,
    the new `slits` window). Their parts: `led`, `hex`, `fold`, `mesh`, `media`, `frit`,
    `logo` (`skins.FAMILIES`), closed solids in the part frame like AG2's, instanced or
    merged as AG2's; slots `led_<accent>` (six accents) and `screen_media_a` to `_d` on the
    neon master, `hex`, `mesh`, `fold_glass`, `frit`, `media_frame`, `logo_back`.
  - Window patterns per mass group (gene `{g}.wpattern`, `systems.PATTERNS`): staggered by
    floor, mixed sizes (0.55 to 1.35 of the window), stepped (each floor a step along: diagonal
    runs), checkerboard, scatter, alternating wide and narrow floors; applied row by row to
    the row's openings (`skins.pattern_ops`), each kept in its bay with its piers; never on
    a door row (its balconies) nor on window types that fill their bays or run as a band
    (`PATTERN_FIXED`); a curtain wall's panes narrow or turn to spandrel instead of moving.
  - A building-wide skin over any glazed system (`skin`: LED strips on every other bay
    line of the body, or fritted glass over the lower 40% of each pane), colored glass
    (`systems.GLASS_COLORED`), so a building shows two or three finishes (its record's
    `ag15.finishes`).
  - M21's bands and curved shafts (`shell._simple_mass`) get facades: each floor's ribbon at
    its group's own sill and head (narrower on alternate floors by its pattern), mullion
    caps (fins on a fin wall, LED strips on an LED system or skin) at every chord joint of a
    curve and at the group's bay along straight walls, clear of mounts and landing doors
    (`shell._simple_facades`).
  - Reach (`genome.reach_of`, `systems.REACH` by district archetype: corporate core 1,
    midtown 0.85, entertainment 0.75, transit hub 0.6, megablock and research 0.45, ...,
    industrial port 0.05): AG15's systems take 0.8 of the era's weight times the reach,
    patterns past the grid, colored glass, skins, crown lights and logos all scale with it.
- **The neighbor rule** (`assetgen/buildings/neighbors.py`): towers (M21's: podium towers,
  towers and landmarks 40 m and taller; `genome.is_tower`) within 150 m of each other,
  outside one complex family, differ in system, (window, pattern), palette (wall, glass) and
  night look (light color, accent), and no two vacant towers stand side by side. A family
  or a tower is a unit; units go tallest first, each drawn again past what its earlier
  neighbors took where it shares any (`genome.make(brief, avoid)`: the era's other systems,
  then a tower pool of glazed, AG15 and panel systems, a system counting as taken where all
  its windows and patterns are; then other windows and patterns, glass then walls, lights
  then accents). What a tower avoided goes into its asset hash. `asset_unique` gains
  `neighbors`: per kind the pairs that share it and, with day and night thumbnails at least
  `THUMB_MIN` bits apart, a failure for any.
- **Night** (`assetgen/buildings/night.py`): the genome's `extra.night`: a schedule by use
  (offices and civic in bands of floors, homes scattered, hotels warm, shops brighter low
  down, industrial; a mixed building drawn office, home or shop) with a share of towers
  vacant (`(0.02 + 0.15 danger (1.15 - wealth)) x 1.5`), its light's color temperature by
  schedule (`LIGHT_W`, `systems.LIGHT_COLORS`: warm, soft, neutral, cool, daylight, magenta,
  cyan), how far its rooms' temperatures spread, an office's band of 2 to 6 floors. Custom
  Primitive Data 30 to 35 (`materials/params.py`); the lit share per hour band
  (`night.HOURS`, `model.HOUR_BANDS`) times AG1's lit share. Crown and edge lighting on
  towers (`crown_light`: LED strips up every convex corner of the body and top masses, a
  band round the top, both) and a lit logo (a ring, bars or chevrons in LED on a dark
  backboard, near the top of the widest front) (`skins.lights`). The night thumbnail
  (`thumb.render(..., night)`: rooms lit as the masters light them at 19:00, glowing slots
  at their shade, the rest dark) is in each building's `ag15` record.
- **Signs**: every one of M20's large slots already had an emissive asset from AG8 (lit
  neon billboards, neon banners, holo-boards in front of facades); AG15 adds their wash on
  the facade by night (Blender's previews, Unreal's play features).
- **Blender**: `ag6_materials` lights the glass and the far proxies by schedule, hour, band
  and color temperature (`_night_rooms`, `set_hour`), `ag6_preview` hangs a spot light under
  each lamp (shadows from the nearest 16) and a point light before each large sign near the
  view; `assetgen materials preview --views core` (the corporate core from the air south of
  it, and `core_street`: its longest avenue or street near the towers at eye level),
  `--hour`.
- **Exporter** (`docs/unreal_export.md`, "From AG15" and "Play features"): `M_CgGlass` by
  schedule and `MPC_CityGen`'s new `Hour` (`STAGE2_VERSION` 8); the play features light the
  streets: a spot light 45 cm under each of the 192 lamps nearest the view (8 with shadows),
  `M_CgLightPool` decals under 768 more, the 32 nearest large signs washing their facade
  (`play.json` version 2).
- `GEN_VERSION` ag15.1, `GENOME_VERSION` 6.

**Numbers** (Delta Megacity, AG14's packs against AG15's, the same model): see
`docs/progress/AG15/README.md`.

## Sky tube fixes (issues #94, #97)

After run-through 2 (citygen side: `docs/citygen_milestones.md`, "Sky tube fixes").

- **Pylons** (#94): citygen's sky tube supports are plain pylons by default (form `column`,
  no `mast_top_m` or `stays`), so AG7's `transit_column` draws a shaft and a cradle across the
  tube, as the sky tubes' columns were drawn before M19; with `transit.sky_tube.supports:
  mast` the model carries M19's masts and AG14's crosshead, legs, tie and stays are drawn as
  before. No code change in `transit_column`.
- **Rings** (#97): `sky_tube` 2 draws the ribs at the model's rings (`attrs.rings` of the
  tube piece: its stretch of the line's evenly spaced rings, [distance along its own line,
  lit]; a model without them keeps one every 10 m from 5 m in, none lit) and on each lit
  one an LED band on the rib's outer face (12 beams, 0.2 m along the line, 5 cm deep) in the
  line's color at full brightness (`streets.materials.led_slot`, slot `led.<hex>` made on
  demand by `slot_spec`, master `emissive`; AG6's catalog puts `led.` on `neon`, which glows
  more by `MPC_CityGen`'s `Night` in Unreal and by the previews' night). The pattern is the
  model's, so it runs on across the 400 m pieces and round a loop's seam.
- **Numbers**: an LED band is 96 triangles a lit ring: Vesper Bay's Crown Loop (654 rings on 17 tube pieces) 133,662 tube triangles with every ring lit, 102,270 with every second, 91,806 with every third (only those 17 pieces, in 16 tiles, differ between the three); Delta's two loops (826 rings, 22 pieces) 168,870. `assetgen build` passes every check on Vesper Bay, Delta Megacity and Greyhook; Nexus City fails two building checks exactly as main does (`asset_unique`: one pair of neighboring towers, `d01.lm.w98n1260.bld` and `d01.lot.e26n1332.bld`, share a facade system; `asset_access`: 2 blocked doors), its 6,459 briefs identical to main's.
- **Exporter**: no code change (`docs/unreal_export.md`, record row "Sky tube fixes").

## Fix: barriers and props at junctions (issue #95)

A fix between milestones, from run-through 2 (Delta in Unreal): barriers and props crossing
the junctions made it hard to tell whether the road geometry itself was still wrong. Tests:
`tests/assetgen/test_ag_barriers.py`; outputs `docs/progress/barriers/`.

- **What crossed what, and why** (Delta on main, measured with the new check): a raised
  road's parapets ran the whole segment (`roads._deck`, 0 to L), through the junction at
  each end and across the other legs' parapets and crosswalks (97 parapets in their own
  junction, 7 in another, 58 on crosswalks); a highway's median barrier and an at-grade
  highway's guard walls ran cut to cut with open ends (`roads._median`), through the
  crosswalks of a signalized junction (57 medians, 10 guard walls) and a few metres into a
  skewed junction; a footbridge's railings ran its whole road (`structures._footbridge`), 30
  into their junctions; M6's quay railings had no keep-outs at all (93 on junctions and road
  ends at the quay); a few furniture props (15) reached the asphalt because AG8's variants
  are larger than M6's placement radii (a bench 2.0 m to M6's 1.8, a dumpster 2.5 by 1.8 to
  2.0 by 1.2). M14's deck ramps drew theirs cut to cut with open ends too. citygen's
  `highway_barriers` walked the centerline through the junctions, but AG8 drops every one
  of them where AG7 draws the median (all of Delta's), so in the assets they never showed.
- **Barrier runs** (`assetgen/streets/barriers.py`, CLAUDE.md's AG7 "Barriers"): every
  barrier a run over spans worked out at gather time, ended at its junction with a ramped
  jersey end or a capped parapet, never within 0.15 m of another leg's carriageway, a
  junction that does not carry it on or another junction at its height, nor within 1 m of a
  crosswalk; a raised road's parapet ends on its cut edge or where its junction's corner pad
  begins. A junction carries a parapet round a raised junction's corners (along its drawn
  pads), a guard wall along an at-grade corner between two guard-walled highways and a
  median across where nothing turns across it, each clipped clear of its legs' drawn
  carriageways, its own lanes, crosswalks, other roads, junctions and building masses near
  it. Footbridge railings end short of their junctions too.
- **Props**: AG8 draws a prop's hashed variant, else the next of its family, whose footprint (2 m up) keeps
  within 5 cm of every vehicle carriageway, junction and crosswalk at its height, else
  leaves the prop out (`props/gather._Fit`); M6's quay railings and median barriers stand at
  most 5 cm onto a junction a vehicle road meets and keep 1 m off a crosswalk, railings also
  off any road's carriageway but a pedestrian street's (`citygen/props.py`
  `_clear_of_roads`); a railing at a promenade's edge stays.
- **Check** (`assetgen/fit/barriers.py`, part of AG14's `asset_clash`): any barrier on
  another road's carriageway, on a junction's surface (a junction's own barriers in one of
  its lanes), on a crosswalk, or through another piece's barrier; any standing prop on a
  vehicle carriageway, junction or crosswalk or through a barrier. It fails on any.
- **Numbers** (Delta Megacity, the same check on main's packs and this fix's): barriers on
  another road 11 to 0, in a junction 139 to 0, on a crosswalk 75 to 0, through each other
  10 to 0; props on a carriageway 108 to 0 (93 quay railings, 6 benches, 4 dumpsters, 3
  bollards, a trash can, a traffic signal); in the model 488 of Delta's 2,838 quay railing
  pieces and 559 of its 2,116 median barrier props are left out; the city builds on the same
  two full-city tries. Every sample: `docs/progress/barriers/README.md`.
- **Open** (the road geometry, #82 and #89): at junctions whose own surface is wrong (the
  five-leg raised `jn.e217s328`, two overlapping junctions round it; corner pads drawn over
  a turning lane) the corner parapets are clipped away rather than drawn across the lanes,
  so those corners are open; a footbridge's stairs start inside its junction.

## Fix: junction surfaces, corners and leftovers (issues #82, #89)

A fix between milestones, from run-through 2 and AG14's open items, on #95's barriers. Tests:
`tests/assetgen/test_ag_junctions.py`; outputs `docs/progress/fix_junctions/`.

- **What was wrong at `jn.e217s328`** (#82, Delta): a highway and an avenue run side by
  side between it and `jn.e170s444`, 125 m up an 8 m ramp; M17 joined their shared
  pavement to both junctions, so each outline held the whole ramp (they overlap by
  2,851 m2) and each drew it at its own heights (M18's curb, running evenly round each
  outline from leg to leg, 1 to 2 m apart where they cross); each drew corner pads in
  sectors 125 m long, straight on from the node past a curving avenue; the slab under a
  raised junction was a flat prism at its node's height, its walls standing through the
  lower half of the ramp (the strips of the run-through's shot); and the avenue's
  sidewalks (M2 lays them along the whole road where its cuts overlap) lay on the ramp.
  The same causes, smaller, ran through every sample (Delta 415 strips over a junction's
  carriageway and 8 over a road's on main, Vesper Bay 416 and 11, Cragmouth 345 and 2).
- **Junction surfaces** (`assetgen/streets/walks.py`): of two junctions whose outlines
  overlap at one height, the larger draws the overlap and the other its outline less it,
  its vertices on the owner's outline at the owner's heights (`_overlaps`,
  `_carriageway`); where a leg runs on inside its junction past 40 m, the outline beside it
  takes the leg's height (`_along_legs`); the slab under a raised junction follows its
  surface (`_draped`); a junction wholly inside an overlapping one draws nothing (declared
  in `street_coverage`); a drawn outline loses the needles the overlay can leave (a vertex
  where it turns back within 3 degrees, `_despike`: Vesper Bay Pinned's `jn.e256s533`,
  whose slab's walls folded) and is paved through holes under 4 m2, as its outline is (two
  touching at a point folded Stacks' `jn.e1134s1550` over a pad); a piece of draped slab
  that would fold is left out.
- **Corners**: a corner's sector follows a leg that bends before its cut, along its own
  line and property line (`_along`, `_meet_along`: a leg turning inside its junction left
  its corner a sliver, and a trash can there over nothing); no corner between two legs
  that run to the same far node (`_twins`); the pads keep off other junctions and roads
  within the check's headroom, the sidewalks beside them and the connector lanes, whose
  runs off the outline in the corners are paved, 2 m off buildings (`_carriageway`, notes
  `paved`); pads, their curbs and a junction's own barriers stand on the carriageway's
  height at the nearest curb (`_edge_z`; an inverse-distance blend of the outline's
  vertices before, off the curb between them); a cul-de-sac gets a sidewalk round its bulb
  (`_bulb`); a corner's #95 parapet follows its pads' edges joined in any order (`_chains`:
  a pad drawn in parts gave two lines meeting end to end, whose end faces folded).
- **Sidewalks and medians**: drawn only where they are off every junction's carriageway
  and every other road's within the check's headroom (`_clip_rings`, `_clear_spans`: the
  overlap's pieces projected onto the line, each stretch checked as its rows draw it,
  mitred at the line's vertices; `roads._median_clip`): M2 lays a road's sidewalks along its
  whole length where its cuts overlap, and M17's long junctions and cul-de-sac bulbs reach
  over their legs' sidewalks. Where a junction or road reaches over only part of a
  sidewalk's width, the stretch's slab goes and the rest of its width is drawn flat at the
  sidewalk's height, with a face down along its open edges (`_fills`, `_fill`; pieces
  under 0.05 m2 or 10 cm wide left out): the corner pads keep off the sidewalks' bands, so
  without it a sidewalk's end beside its junction was left open (Delta 459 m2 over 522
  sidewalks, a traffic signal 1.08 m over the ground).
- **Steps** (#89): an outline vertex on a leg's cut takes the height of the road row it
  lies on (`_run_z`: the cut row, or a mitred row at a bend just past the cut that reaches
  back over it, else the road's side past the cut), and the side points of the road's rows
  within 3 m past the cut that fall on the outline become its vertices at the road's height
  (`_road_rows`, `_with_corners`), every row to its far cut on a road under 12 m between
  its cuts (leg `far`: Pinned's `rs.e312s524` runs 6.4 m between two overlapping
  junctions, its far row on the owner's outline); a junction level at its node takes them
  too.
- **Props and plants** (#89, AG8): a standing prop on a raised junction's corner pad stands
  with its foot on the pad as AG7 triangulates it (`_RaisedCorners.pad_top`: a pad follows
  its nearest curb, 0.78 m under a trash can on Stacks' `jn.w579n1145`, which climbs 5 m);
  one in a raised junction's corner or its legs' rights of way inside their cuts, at the
  junction's height, on no pad, carriageway or sidewalk AG7 draws, is left out (AG7's notes
  `raised` with every corner's sector and `rows`: between two twin legs no corner is
  drawn, and a highway's corner has no pad); the #95 variant fit keeps props off the lanes
  AG7 paves; on a terrain city a quay's railing stands with its foot (the variant's lowest
  posts, as AG14 takes them) on the quay as AG7 draws it (`_quay_tops`: the quay piece made
  again with AG7's code, the highest of its paving and coping, its rows mitred at bends;
  `_Tops`), and a plant on the ground with its foot's middle 5 cm into the ground
  (`_seat`: a shrub's foot is its crown's underside, off its pivot, which floated over a
  hillside green's slope).
- **Checks** (AG14): `asset_clash` fails on a sidewalk, junction corner or median over a
  junction's carriageway or another road's within the headroom (`fit/strips.py`);
  `asset_grounded` fails on any step over 2 cm (0.15 m before) and on floating quay
  railings and shrubs (`FAILED`); other props and plants stay listed.
- **Numbers** (main's street packs measured with the new checks, against this fix's;
  `assetgen streets`, `props`, `ground`, `fit` on the same models): roads with a step
  over 2 cm onto their junction, Delta 1 (0.022 m) to 0, Vesper Bay and its Decks 2
  (0.102 m) to 0, Pinned 2 (0.43 m) to 0, Stacks 2 (0.349 m) to 0, Cragmouth 8 (0.125 m) to
  0 (largest left 0.002 to 0.015 m); sidewalks, corners and medians over a carriageway,
  Delta 415 and 8, Vesper Bay 416 and 11, Decks 413 and 3, Pinned 432 and 5, Stacks 408 and
  6, Cragmouth 345 and 2, all to 0; things off their surface, Delta 6 (5 trash cans at raised
  corners, a street light) to 1 (the street light, 3.9 cm), Cragmouth 533 (313 quay railings,
  214 shrubs, 4 trash cans, a signal, a conifer) to 0, the others 0 but Stacks' signal 22.5 m
  up at a highway junction (over nothing on main too). Every check of the stages passes on
  the six cities. Table: `docs/progress/fix_junctions/README.md`.
- **Exporter**: no code change (`docs/unreal_export.md`, record row "#82, #89").
- **Open** (#105): the top of `jn.e217s328`, whose legs meet it between 0.8 and 12.3 m, on
  M18's curb-run surface (its pads and slab edges at odd angles); a cul-de-sac's road ends
  square on its cut short of its bulb's curve (a carriageway wedge, also on main); AG7's mitre bulge at a sharp alley hairpin
  (Decks' `rs.e1681s1093`; the mitre is in `streets/path.py`, in AG12's and AG13's code
  hashes too); sidewalk slivers under 10 cm (Delta 9.7 m2); Stacks' signal; AG14's grounded
  rule takes a thing as resting when one of its five feet is (fixed: "AG14's grounded rule"
  below). M17's long junctions and the
  deck girders under junctions are the road recheck's.

## Fix: a median under a paved lane (issue #114)

On Nexus City (not one of #104's six) `asset_clash` found the median of the highway
`rs.e230s1005` 0.299 m into its own junction `jn.e211s944`: #104 paves a connector lane's
run off the outline within the corners between the legs (`walks._carriageway`, notes
`paved`), keeping it off the roads that reach into those corners (`_roads_near`), but took
only the corners with a sidewalk (`barriers.junction_area`), and a highway's corner has
none, so the run was paved over the leg's own carriageway past its cut, under the median's
end (#103's median stops 0.15 m off the junction's outline). `_roads_near` now takes every
corner's roads (`junction_area(..., every=True)`), the leg's own among them; a junction
paves less only where a road draws its carriageway anyway. Results: Nexus City's fit passes (a full assetgen build: no clash, nothing off its surface); on #104's six cities (main's models, this fix's streets, props and fit) streets and props pass, no clash and no step over 2 cm (roof plants aside: those runs build no roofs).

## Fix: quay stairs closed (issue #131)

Found in a gallery render of a canal: AG7's quay stairs (`streets/water.py`, `_stair`) had
both ends open and an outer side that ran straight above the treads, so from along the water
one looked into a flight's top end and through it. A flight is now a solid from the quay
wall's foot: a tread per step, a riser per step but the first (it starts one step under the
paving), its outer side one polygon up to each tread, and both ends closed. Test
`test_quay_stairs_are_closed`. Results: `assetgen streets` and `fit` pass on all nine cities
with quays (main's builds); the street goldens are written again. Before and after:
`docs/progress/fix_quay_stairs/`.

## Fix: asset checks, AG15's follow-ups, roof traces and the Unreal tests (issues #83, #85, #88, #90)

A fix between milestones, from run-through 2's open items. Tests:
`tests/assetgen/test_ag_night.py`, `test_ag_brief.py`, `test_ag_props.py`,
`tests/test_unreal_play.py`, `tests/test_unreal.py`; outputs `docs/progress/fix_assets/`.

- **AC units and ivy on slopes** (#88, Cragmouth): M20 hangs AC units and facade greenery on
  a floor's facade at a height over the ground where they hang (`props.Ctx.facade_spot` adds
  what the building's frame stands over the ground there), but the briefs took that height as
  one in the building's frame, and AG8 lifted it by the building's `base_m`: on a slope they
  stood off by the ground's rise from the base (the AC unit "on glass" hung 1.4 m low in front
  of a window; the 64 ivy patches "off their walls" were over or under every wall of the edge
  the brief read them on). The briefs now give them their height in the frame
  (`brief.frame_z`, `FLOOR_MOUNTS`), so AG3's panels and trellises sit where they are and the
  mount check reads them there, and AG8 lifts them by the ground where they hang; M20 puts
  none on a wall the ground buries at its spot (`facade_spot`: 31 ivy patches and 12 AC
  units were under the ground; Cragmouth's model loses them, nothing else moves). The 68
  counted off their walls now are ivy whose middle stands 1 to 4 mm over the top of the wall
  the brief locates it on (M20 hangs it at a floor equal to a mass's top), counted apart.
  The ground floor's shop signs, awnings, wall lights and cables keep their heights over the
  base: M20 measures them over the street too, but AG3 and AG5 build the shopfronts under them
  from the base (lowered to the street on a slope with their band opening kept), and at the
  street's heights they cut those shopfronts on downhill facades (a first try here turned
  hundreds of Cragmouth's shopfronts into flush doors). Matching the two is open.
- **A unit's door that faced a neighbor** (#88, Cragmouth's blocked door, Nexus City's two):
  M3's unit edge cut a corner the footprint's tidying moved, so the unit's nearest wall was
  an end wall facing another building, and its door opened onto it; a unit whose nearest
  wall faces another building now sits on a facade within `brief.UNIT_REACH_M` (2 m) more
  that faces its own street (`unit_loc`; 220 Cragmouth, 208 Nexus and 174 Decks buildings
  move a unit). A main entrance on a wall a neighbor stands against whose building's one
  street facade is all shopfront comes in through that shopfront's door (`Band._share_shop`,
  Nexus City's shanty `d07.lot.w84s879.bld`); a path that grazes a neighbor's wall is not
  walled off (Nexus City's site door, its walkway ending on the corner its party neighbor
  touches). Doors facing a neighbor (counted apart): Cragmouth 325 to 276, Nexus 322 to 263,
  Saltreach 241 to 199, Decks 374 to 302.
- **A hero's system** (#88, Nexus City's `asset_unique`): the neighbor rule goes tallest
  first, and a landmark's system is its kind's (`systems.LANDMARK_SYSTEM`), so Nexus City's
  166 m spire, after a 192 m tower beside it, kept the curtain wall that tower had drawn. A
  hero's or a type's system drawn from weights is now drawn again past its neighbors'
  systems within those weights (`genome.make`).
- **Vesper Bay Decks** (#88): `d05.lot.w576n1053.bld` is gone with #106's layout (the city
  builds on its first try); every check passes on main and here.
- **Saltreach Free Port** (#88, from #103): an angled fin at the end of a podium facade
  reached round the corner in front of a 2 m edge whose lane is 0.47 m out (no sidewalk),
  4.25 m up (`over_road`); no fin near a facade's end now reaches in front of the next edge
  where that faces such a road under the headroom (`shell._corner_road`).
- **Nexus City's `asset_clash`** (#114, a median under a paved lane): fixed on main by #117
  (above), merged into this branch.
- **The neighbor rule in a regeneration** (#90): a tower's genome depends on its neighbors
  within 150 m, so a district regeneration could change towers outside the district. As
  M21 holds forms (`Frame.old_towers`), in a city its build state says a regeneration made,
  every tower outside the last edit's district whose brief is unchanged keeps the genome
  its record has (`neighbors.held_towers`: drawn again past what it avoided, which the
  records now keep, `ag15.avoided`; `ag15.held`), those go first and the rest avoid them.
  The old genomes come from the assets in the build folder (a regeneration in place; with
  `--base` into another folder, copy the base's `assets/manifest.json` there first).
  `assetgen brief seam BASE REGEN --district NAME` sorts a regeneration's changes in the
  briefs and the genomes (`briefdiff.genome_seam`). Nexus City with Midtown regenerated in
  place: 192 towers held, 0 genomes changed outside it among the 5,746 buildings whose briefs
  are the same; with Corporate Core, 103 held. On these two the rule without the hold would
  have moved none either; the unit test builds a city where it does.
- **Sign washes and lamps on terrain** (#90): the play features' sign washes stood at the
  slot's height over 0, not over the building's base (`unreal_play.sign_washes`); the
  Blender previews' lamp lights, washes and sign pages likewise (`materials.preview._Lift`).
  The lamp values were checked by night in Unreal on the test suite's small terrain and deck
  cities (each a blockout import into a throwaway project of its own, `--check` with night
  views; a stage 2 import of those went past the memory watchdog): 191 lamps lit and 768
  light pools in each, a hillside billboard washed at its own height, the deck's streets lit
  under the slab and on it, every roof and facade trace hit (36 and 48). Street lamps
  1500 cd, wall lamps 400, washes 600 and `PoolStrength` 1.0 are kept. Both checks fail only
  on streaming (the small cities lie within the view range, as #85 found).
- **Roof traces** (#83): run-through 2's five Industrial Port misses (four yards, one open
  shed beside the player start) had their roof hulls: a stage 2 shell's actor starts at its
  street front's top (one storey under 7.5 m: the front's band), so a yard's shell spans
  7.5 to 10 m and its roof stands 2.5 m over its bounds' bottom, and an open shed's shell is
  its roof slab alone; the check counted a hit only 3 m over that bottom. It now counts 3 m
  over the ground the building stands on, a stage 2 building's pivot (its base) where that
  is lower (`check_city.collision`). Checked offline against Delta's packs (the hulls, the
  street fronts' complex collision and the shells' where they have no hulls, traced at the
  check's points): the old rule misses exactly those five of the 12 buildings around the
  start, the new one none; on Cragmouth's 7,068 buildings 26 to 0. Delta's own `--check`
  could not run on the Windows PC within the session's memory limit (2 GB of RAM kept free:
  its stage 2 import loads about 53,000 meshes, #84); the stage 2 small city's `--check`
  passes (#85's test).
- **The Unreal tests** (#85): `test_unreal_import_stage2_small_city` switched the small city
  from stage 2 back to the blockout and found another actor digest: the importer updates an
  actor in place when both layers have its key (the same class, as `manifest_changes`
  counts it), and the blockout's update set the mesh, location and tags but left what stage
  2 had set (slot materials, collision profile, cull distances, shadow, HLOD, rotation).
  `import_city.unstage` gives such an actor the blockout's settings again; the digests then
  match (5,727 actors, every row the same; `CITYGEN_UE_DIGEST_ROWS=1` writes them, and the
  test names the rows that differ). `test_unreal_import_small_city` failed on streaming: the
  small city (2.4 km) lies within the default 1.5 km view range from anywhere, so a teleport
  loads nothing new; it streams at 600 m now (`SMALL_VIEW_M`). Both pass on the Windows PC
  (42 and 10 minutes).
- **Goldens**: `GEN_VERSION` fixassets.4. Citygen: Cragmouth's model and blockout plan (M20
  leaves out the 31 ivy patches and 12 AC units under the ground; nothing else moves); every
  other city is main's byte for byte. Assetgen (`tests/assetgen/goldens.py`): the small
  city's and the samples' briefs (units on their own street, AC units in the frame), the
  small city's asset manifest, files and materials, and the Vesper Bay shells (the neighbor
  rule, the fins). Left for the Mac: Nexus City's brief golden (since the moorings fix the
  Windows PC builds a Nexus City model other than its golden, the same on main) and the props
  golden (#92). The streets, ground and water goldens do not move (this fix changes none of
  those stages and no flat city's model).

## AG17: road surfaces by construction

**Built.** From run-through 2's road recheck (scope 14.18), after stage 1's M22 (PR #142):
AG7 drew each road, junction and sidewalk from its own idea of where its edges were, and the
pieces agreed only within tolerances (three exit finders, two cuts, AG14's 3 cm and 1 m
matching, inverse-distance junction heights), so they still overlapped, left gaps and
stepped where they met (#105). M22 keeps one exact map of every road surface in the model;
AG17 draws AG7's street pieces from it, so two pieces meet on the same vertices at the same
heights by construction. Tests: `tests/assetgen/test_ag_junctions.py`,
`test_ag_triangulate.py` (and the street, barrier, deck, fit and props tests updated);
outputs `docs/progress/AG17/`.

- **Faces** (`assetgen/streets/pave.py`): a road piece draws its carriageway faces, bends,
  walking surface and median, and a side's sidewalk bands where no sidewalk piece draws
  them; a sidewalk piece its side's curb band, furniture zone and clear path; a junction
  piece its carriageway, corner pads and bulb (a cluster's whole surface; the junctions M22
  keeps as M18 left them, `attrs.unbuildable`, as they are). Piece ids, kinds, keys and
  `replaces` are as before; a road or sidewalk with no faces (a cluster's inner road) has no
  mesh and is declared covered.
- **Meshing** (`triangulate.triangulate_face`): a face's stored vertices in order, never
  split or dropped (holes that touch each other or the outer ring at a vertex are joined
  there first), clipped ear by ear with the shortest new diagonal first (`_clip_best`: a
  long ribbon comes out as a strip; the plain ear clipper's fan left slivers along a 700 m
  highway that cut across its vertical curves, more than the Delaunay pass could flip);
  its interior samples inserted as Steiner points strictly inside, by an exact point walk
  and edge splits; Lawson flips across every edge that is not boundary. Integer
  orientation and in-circle tests: the same triangles on every machine.
- **UV0**: a road or sidewalk face's vertex on one of the map's rows takes that row's
  (station, offset) (`roads.row_uvs`, through citygen's `pavement.Road`, as M22 lays the
  rows), so the paving runs along the road with no squeeze outside a turn; a bend's and a
  junction's faces in plan.
- **Heights** (`pave.Index`, built once on the street stage's context; every piece's inputs
  carry each vertex as [x, y, top, z, z over ground] in millimeters): a vertex's height over
  sea level is the map's z plus the finished ground there; the face's lift adds 50 mm for
  carriageways, junctions, bulbs, bends and walking surfaces (`ROAD_DZ_MM`), 200 mm for curb
  bands, sidewalks and corner pads, 70 mm at a curb ramp, and 200 mm for an avenue's,
  street's or service road's median of a meter or more (an island), level with the road
  (its cut-through, concrete) under a crosswalk and from it on to a road end within 40 m. Curb ramps (`Index.ramps`) drop
  the curb band's vertices beside a crosswalk's end or a garage, loading or gate entrance,
  at least the one nearest each (a band edge is sampled every 4 m or less and never split,
  so the ramp's slope runs across the furniture zone to its far edge).
- **Curbs and walls** (`walls`, `draw_walls`): where two faces meet at different lifts, the
  higher face's piece draws the wall between them, the same stored polyline at the two
  heights; the right of way's outer edges go down into the ground at grade (`bottoms`: 20 mm
  in), to a raised road's 0.45 m fascia, an embankment's fill, a deck street's slab top.
  Where walls of several faces meet at a vertex the faces only touch at (two pads meeting at
  one curb vertex, a junction pinched at a point), the second and later take a vertex on
  that edge (`Mesh.wall_mm`'s split), so no two run up the same edge the same way.
- **Decks**: a raised road's girder runs between its cuts only, capped on its port lines,
  its soffit 1 cm past the fascia; a raised junction stands on a slab of its own (its
  legs' deepest `DECK_D`, down to the ground where it is low), with its edge on its ports
  from 0.45 m under the seam to its foot (0.1 m under its face where it lies in a cut); no
  girder runs under a junction.
- **Marks** on the faces as drawn (`Surface`): lane lines, stop lines, arrows, manholes,
  drains and patches with rows at the map's own stations (`roads.map_stations`, through
  citygen's `pavement.Road`), crosswalk stripes and tactile paving in rows every 2 m over
  the faces that hold them (a crosswalk lies on its road's carriageway and median faces, or
  a junction's), tree pits on the sidewalk.
- **Bends**: a bend face (a road's stretch where a band would fold) is one face at the
  carriageway's height over the whole right of way; its curb lines go in as Steiner points
  every meter, asphalt where a triangle lies within the carriageway's half width and its
  lanes' corridors (0.5 m wider), the district's paving outside, concrete on a road with
  no sidewalk (the inside of a fold no lane crosses: no building or barrier check takes it
  for the carriageway). A junction's carriageway part apart from its main one (a cluster's
  gore between two roads) is asphalt only where its triangles lie in its connector lanes'
  corridors (0.5 m wider), paving elsewhere.
- **Barriers** (`barriers.py` reworked): a run's spans go from cut to cut, less where its
  band would leave the road's own faces (M22 cuts them where another road's overlap) or come
  within 1 m of any crosswalk (spans never meet end to end); every end at a cut lies on the
  road's port line
  (`Road.port_frame`; `roads.port_lines`: the outermost vertices of the edges the road shares
  with the faces at that end, its junction's or the road it goes on as, port edges and seams,
  within a road's width of the cut) and is `join`, `open` or `stop`. A junction's corner
  parapets (raised) and guard walls (at grade) run along the boundary of its faces
  (`_loops`) from one leg's outer port vertex to the next, on their port lines where those
  are straight (within 2 cm; else square to their own edge), out of the junction's
  connector lanes (cut and capped where the section, at twice its reach for the sweep's
  mitres, meets a lane's corridor with round ends, `_off_lanes`; a hit outside a sharp turn
  cut 1 cm either side of its vertex), split where the edge
  turns back or passes a vertex twice (`_split_sharp`); the median across runs between the
  two port middles where no connector lane crosses or runs along it.
- **Retired**: `path.first_exit`, `Road._edge` and `CUT_TOL_M`, `_with_corners`,
  `_cut_run`, `_run_z`, `_road_rows`, `_surface` (inverse-distance heights), `_sectors` and
  its duplicate `_corner`, `_fills`, `_fill`, `_clear_spans`, `_clip_rings`, `_overlaps` and
  the `_carriageway` seam, `_along_legs`, `_despike`, `_draped`, `roads._median_clip`,
  `roads._make`'s tidied line, `barriers.Keepout`, `clip_line`, `junction_area`,
  `near_of_junction`, `leg_ends`, `corner_points`, `_level_with`.
- **Checks**: `street_watertight` (new, `streets/watertight.py`, on the packs read back on
  integer millimeters): for every segment of every edge two faces share, each face's piece
  draws the segment between its two stored vertices at the heights it draws them, and that
  mesh edge lies in exactly two triangles of all the street surfaces (the two faces', or a
  face's and its curb's); a missing segment is a gap (measured in plan to the nearest edge
  its piece draws), one in a single triangle is open, in more drawn twice. AG14's step check
  (`fit.seams`) compares a road's and its junction's pieces exactly at the map's port
  vertices, faces of one class (a sidewalk ending on a carriageway is a curb); its strip
  check reads the packs as before.
- **Footbridges** (out of M22's map, which has no faces for them): a footbridge's road
  piece draws its walking surface on its own profile from where its line leaves the
  junction at each end (`roads.walk_span`, the junction's outline) and its girder under it,
  the sides rising to the surface (no face draws a fascia there); the bridge piece's
  railings and stone parapets run along that surface too, each `FOOT_CLEAR_M` (0.15 m) off
  the faces of the junction at its ends (corner pads too) at its own offset
  (`barriers.road_runs`, #95's rule; M22's cuts fall about 2 m further in, past the top of
  the stairs). Found on the materials golden: the first AG17 build left
  footbridges with an open girder, no surface and their railings 2 m short at each end.
  (Faces of the map since #147, below; `walk_span` retired.)
- **AG8** (`props/gather.py`): props keep off the map's carriageway faces (`_Fit`, at the
  height of the nearest vertex); a raised junction's corner is its faces (`_RaisedCorners`:
  a standing thing in its reach at its height on no face of the map is left out, one on a
  pad stands on it as AG7 triangulates it); a median barrier prop of a road with no faces
  (a cluster's inner road) is left out.
- **Exporter**: no change (`docs/unreal_export.md`, "From AG17").

Every sample, the pinned, stack and deck demos and Cragmouth with the final code
(`assetgen build`, models from M22's main): street pieces, triangles, the watertight
check's shared segments and its not drawn / open / twice, AG14's steps and strips, every
clash, and the assetgen checks that fail (all of buildings or water, whose code AG17 leaves
as it was: Delta's #144, Vesper Bay Pinned's two buildings with one thumbnail, Nexus's water
gap on main's water stage, Cragmouth's skybridge clearance and landings and a roof vent).

| City | Pieces | Triangles | Segments | Not drawn / open / twice | Steps | Strips | Clashes | Failing |
|---|---|---|---|---|---|---|---|---|
| Delta Megacity | 8,827 | 1,586,582 | 196,763 | 0 / 0 / 0 | 0 | 0 | 0 | asset_envelope, asset_unique, asset_grounded |
| Vesper Bay | 9,019 | 1,457,809 | 210,886 | 0 / 0 / 0 | 0 | 0 | 0 | none |
| Saltreach Free Port | 5,484 | 815,542 | 118,555 | 0 / 0 / 0 | 0 | 0 | 0 | none |
| Nexus City | 9,617 | 1,471,296 | 223,841 | 0 / 0 / 0 | 0 | 0 | 0 | water_gaps |
| Greyhook | 4,450 | 833,821 | 128,893 | 0 / 0 / 0 | 0 | 0 | 0 | none |
| Vesper Bay Pinned | 9,817 | 1,459,583 | 219,929 | 0 / 0 / 0 | 0 | 0 | 0 | asset_unique |
| Vesper Bay Stacks | 9,790 | 1,488,107 | 217,981 | 0 / 0 / 0 | 0 | 0 | 0 | none |
| Vesper Bay Decks | 9,945 | 1,606,122 | 219,812 | 0 / 0 / 0 | 0 | 0 | 0 | none |
| Cragmouth | 11,119 | 1,803,719 | 228,098 | 0 / 0 / 0 | 0 | 0 | 0 | asset_clearance, asset_landings, asset_grounded |

Delta before (M22's main) and after: 8,827 street pieces both; 1,288,343 triangles to
1,586,582 (roads 261,668 to 357,973, junctions 217,036 to 362,476, sidewalks 346,999 to
373,423, crosswalks 20,202 to 50,284); roads inside their junctions with no mesh 8 to 246
(the clusters' inner roads); corner pads 3,248 (269 left out) to 3,594 (none). The
watertight check on M22's own packs: 361,103 sides of shared segments not drawn, 29,306
open (the old pieces found their own edges, off the map's vertices); after: 0 and 0.
Goldens: `golden_streets.json`, `golden_props.json` and `golden_ground.json` rewritten (the
street tiles drawn from the map, props keeping off its faces, the ground stage's code hash
holding `streets/path.py`, from which `first_exit` went), and `golden_hashes.json`'s
`ag6.testport_materials` (the small city's street contribution: entries, hashes, triangles
and walkway lines drawn from the map, no entry for the clusters' inner roads and sidewalks,
which have no mesh); `golden_water.json` unchanged. The materials golden moved with AG17,
not with the suite's order: run alone, main passes its own and AG17's code its new one.

Open:
- AG14's grounded rule (#105's last leftover): `fit.build.grounded` takes a thing's
  smallest foot gap where fewer than three of its five feet touch, so one foot is enough.
  The third smallest, as its description says, finds roof equipment AG4 seats on fewer
  than three feet (Vesper Bay 4 AC units, Delta an AC unit and a second roof vent); a fix
  of AG4's seating first, then the rule.
- A junction's corner barrier ends square to its own edge where its leg's port line is not
  straight within 2 cm (a curved port), not on the port.
- Curb ramps lower the curb band's stored vertices, which are never split, so a ramp slopes
  across the furniture zone to its far edge; a short flared ramp needs ramp vertices in
  M22's map.
- Junctions M22 keeps as M18 left them (`attrs.unbuildable`) and Cragmouth's steep hillside
  junctions are drawn as their faces are, steep where the map is: Delta's `jn.e170s444`
  (drawn grade 0.9) has a corner pad folded up between the road at grade and its ramp 10 m
  up (`docs/progress/AG17/`); a surface there is M22's to fit. (Unfolded by the pavement
  map fixes, #147, below.)
- Street triangles rose by a quarter (bends' curb lines as Steiner points every meter, the
  map's interior samples, curbs as walls), within the budgets; AG16's to weigh.
- The Unreal check after AG17 (an import over M22's, shots of `jn.e170s444`).

## Fix: footbridges and folds on the pavement map (issue #147)

M22's map had two gaps AG17 drew around (stage 1's log has the map's side,
`docs/citygen_milestones.md`, "Pavement map fixes (#147)"): footbridges outside it, and a
corner pad folded up in Delta's `jn.e170s444`. Both are the map's now, so AG17 draws them as
it draws everything else:
- **Footbridges** (`streets/roads.py`, `barriers.py`): a footbridge's road piece draws its
  walk face as stored, up its stairs on the stations of its profile's knots, its outer
  edges walled down as a raised road's fascia and its girder under it from cut to cut (its
  ports, at its stairs' feet); `roads.walk_span` and the piece's `walk` input are retired.
  Its railings run within its cuts, `FOOT_CLEAR_M` off the junctions at its ends at their
  own offset as #95 kept them, so they begin where it leaves the junction whose slot its
  stairs stand in. `street_watertight` covers its seams with its junctions: Delta's 17
  footbridges meet their junctions in 34 shared edges, 40 segments, each drawn by both
  pieces on the same millimeters in exactly two triangles.
- **`jn.e170s444`**: its pads drawn from the unfolded map (drawn grade 0.896 to 0.225); its
  steepest street triangle 75 to 36 degrees (0.85 m2 at the gore's tip, 34 on main), its
  triangles over 10 degrees 103 to 42.

Delta Megacity with the fix (`assetgen streets`, `fit`): 8,827 street pieces, 1,588,948
triangles (1,586,582 on AG17's main), 196,813 shared segments checked (196,763), 0 not
drawn, open or drawn twice; no road steps onto its junction (4,430 legs), no clash, every
grounded thing on its surface. Goldens rewritten (every city's model moves with its
footbridges' faces, so do their briefs and packs): `golden_streets.json` (the small city and
Vesper Bay), `golden_props.json`, `golden_ground.json`, `golden_water.json` (Vesper Bay's;
the small city's water is unchanged) and `golden_hashes.json`'s small city briefs, AG1 files
and AG6 materials and the five samples' briefs; the Vesper Bay buildings, the spike and the
triangulation are unchanged.

## Fix: AG14's grounded rule, roof parts on all their feet (issue #105)

The last item of #105. `asset_grounded` took a thing as resting when one of its five feet
was within 2 cm of a surface (the smallest gap where fewer than three rested); it takes the
third smallest now (`fit.build.rest_gaps`), and a dunnage frame's own top no longer holds it
up (each frame its own owner). AG4 seats every roof part on all its feet: `roofs.Stand` reads
the faces facing up of what the shell has drawn and the frames placed so far as AG14 reads
the packs; a roof item is laid out and tested, frame and item (`_lay`, `_stands`), else moved
toward its roof's middle 0.25 m at a time up to 6 m (`_inward`); on a form it sits at its
feet's lowest drawn roof where that rises under `LEG_MIN`, else at the form's top on a frame
whose legs reach the drawn roof under each foot (`_seat`, `_legs`); huts, vents and
skylights take only spots where they stand. #89's quay railings and shrubs fail where no
foot rests (their seat), and are reported on fewer than three, as the other props and
plants. `GEN_VERSION` fix105.1.

On main's AG4, 56 of Delta's roof parts did not stand on all their feet (35 AC units, 15
frames, 4 tanks, 2 vents, #144's two among them); now none on Delta, Cragmouth (its #144
vent too) or Vesper Bay. Cragmouth reports 2,406 props and plants on fewer than three feet
(2,060 shrubs straddling retaining walls and cliff edges), not failing. Goldens:
`golden_hashes.json`'s small city AG1 files and AG6 materials and the Vesper Bay buildings.
Renders and reports: `docs/progress/fix_grounded/`.

## Fix: one-building failures on M22's layouts (issue #144)

The checks that failed on one or two buildings in Delta, Cragmouth and Vesper Bay Pinned
(#156 fixed the roof vents and AC unit):
- **`asset_envelope`** (Delta `d02.lot.e465n764.bld`): `rings.tidy` closed a spike by a chord
  from end to end; at a 4 cm slit beside a wall the chord stood up to 4 cm outside the
  footprint. Of the chord and the shorter leg's end moved onto the longer leg's line, the
  way whose new edges keep nearest the outline wins (`_deviation`).
- **`asset_unique`** (Delta's two open sheds 6 bits apart, Pinned's 0): the thumbnail drew
  no pillars or roof equipment (`thumb.DRAWN` has them now), and an open shed showed only
  its roof's color; it is roofed in its cladding (`hangar`, the wall tint: `roofs.open_shed`)
  and its columns painted in it (`pillar` style `painted`). Delta's pair 60 bits apart,
  Pinned's 91.
- **`asset_clearance`** (Cragmouth `d02.lot.w1085n239.bld`): the shanty's roof barrel, and
  the megablock's antenna farm, placed without `types.put`'s corridor test, keep off the
  corridors over the roof.
- **`asset_landings`** (Cragmouth `d05.sb.e1557s268`): a skybridge end farther than 1.5 m
  from every wall meets none (`connections.wall_of`; the brief files it under its nearest
  wall): on a roof of the building at its deck it lands there (`roof`, `on_roof` in the
  check, apart), else `no_edge`. Cragmouth's three podium decks.
`GEN_VERSION` fix144.1. Every check passes on the three cities. Notes:
`docs/progress/fix_one_building/`.

## Fix: water no body has, and a crack in the bed (issue #140, #144's Nexus `water_gaps`)

Stage 1's log has the model's side (`docs/citygen_milestones.md`, "Water coverage fixes"):
every part of the map's water is now a water body's, so AG12 draws water wherever the
blockout's sea sheet it takes used to show. AG12's side:
- **`water_coverage`** (`water/checks.py`, `uncovered`): besides each body's own water, the
  water a blockout sea sheet showed (the map less its ground: the land less the rivers,
  channels and waterways) must be a body's or under a bank's band (its line, `width_m` out)
  wherever AG12 takes the sheet (replaced or dropped); a part of 1 m2 or more left over fails,
  named by the tile of the sheet over most of it. A sheet fills its whole tile under the
  ground, so taking it over water no body has leaves a hole to the sky. On main's Nexus City
  it fails (`t+06+04` 36,703 m2, `t+06-03` 22,617 m2); with the model's fix every city passes.
- **Bed seams** (`water/grid.py`, `_Sides`): the lattice mesher clips the cells the region's
  edge crosses and meshes the rest whole. Where the edge only touches a lattice line at a
  vertex (Nexus City's `sep.e126n468.bank.w5n461`: its dry strip ends on x = -28 at
  (-28.00, 463.39)), the clipped cell had that vertex and the whole cell beside it did not, a
  T-junction, here a 0.15 m crack in the bed that the gap check's waterline point lay on.
  Every cell and clipped piece now takes the clipped pieces' vertices on its sides; a cell
  with none is meshed as before (on main's Nexus City model two of 111 tiles change, two
  triangles more, and `water_gaps` passes).

Nexus City with both (`assetgen streets`, `water`, `fit`): 19 water bodies (18), 115 tiles
(111), 1,597,191 triangles (1,575,257), every water check passing; 9,617 street pieces
passing; nothing off its surface and no clash. Every other city's `assetgen water` passes.
Goldens rewritten (every city's model moves with its water): `golden_water.json` (the small
city and Vesper Bay), `golden_streets.json`, `golden_props.json` and `golden_ground.json`
(the small city; Vesper Bay's street tiles keep their bytes, its `all` moves) and
`golden_hashes.json`'s small city briefs, AG1 files and AG6 materials and the five samples'
briefs; the Vesper Bay buildings, their shells, the spike and the triangulation are
unchanged. Notes: `docs/progress/fix_nexus_water/`.

## Fix: bridge piers out of the channel (the city open items)

AG7's `_piers` stood `max(1, run / 40 m)` piers evenly over every stretch of water a bridge
crosses, so every canal and river crossing under 80 m had a pier in its middle (Delta on main:
19 piers, 9 in canals), and LG7's boats on two Old Town canals turned short of them.
`structures.pier_spots`: a stretch of `CLEAR_SPAN_M` (45 m) or less is spanned whole; a longer one
keeps its piers from each shore out to the navigable channel's edge (`CHANNEL_M`: river 40,
canal 8 m, at most half the width, citygen's transit rule; the sea none, evenly as before),
`PIER_HALF_M` off it, the channel one span. Check `street_channels` (`streets/checks.py`, from
each bridge piece's inputs and its piers' notes): no pier in a channel or a short crossing.
Delta: 14 piers, none in a channel; every boat route of LG7 runs whole. Results:
`docs/progress/city_open_items/`.

## Fix: station stairs and elevators (the station stairs)

Citygen's station stairs (`docs/progress/station_stairs/`) are structures of kind `stair` (a
footprint, the walkway's line along its flights and landings, `attrs` frame, length, width,
flights, a flight's rise and run) and `elevator` (a footprint, its stops, `doors`), which the
blockout draws (`blockout._station_stair`) and AG7 replaces by key (`streets/transit.py`,
`maker_for`): `make_station_stair` draws each flight as AG10's (`decks._flight`: a block a step
on a sloped soffit, stringers and handrails both sides), a concrete landing the stair's width
and a flight deep at each end of every flight with guard rails round its open edges (`_rail`;
the top landing open toward its bridge), an elevated stair tower's steel posts at its corners
and its landings' inner ends, a metro well's lining (facing in, `concrete.dark`), floor and
parapet round its opening; `make_station_elevator` a glass shaft between steel corner posts
with bands every 3 m, a concrete shaft under the ground down to a concourse, its machine room
and a cab door at each stop above the ground on the face toward its way. Test
`test_station_stairs_and_elevators_drawn`: every point of a station stair's walkway has a
tread or landing under it, every elevator a shaft round it. The streets' code hash moves every
street tile's hash (goldens rewritten).

## Fix: station shafts (after the station stairs)

Citygen's station shafts (`docs/progress/station_shafts/`) leave AG7's code as it is: no
station stair or shaft stands on a face of M22's pavement map any more (corner pads included),
so AG17 paves over none, and M16's ground cover (AG13's ground) already left every stair and
elevator out. A shaft in a station entrance cut into a building's ground floor
(`attrs.entrance`) is drawn by `make_station_elevator` as any other, its machine room
(`SHAFT_HEAD_M` 3 m) under the floors kept over the opening from 4.5 m; the building's cut
masses are drawn by AG1 to AG5 as the access fixes' gateways. On a terrain city a station
stair's and shaft's heights are over the ground at its middle, the `ground_c` AG7 seats it on.
Assetgen's goldens move with the models (the briefs of the buildings cut and of the cities'
moved stations, Vesper Bay's street tiles).

## AG16: performance

**Built.** Scope 14.17, issue #96: a whole city's runtime and import cost in Unreal,
measured on the Windows PC (RTX 4070 Ti, 32 GB, decision 13.4's target), then cut at its
source, before stage 3 builds on it. Delta Megacity as main built it (65d5ba8, model sha256
`6a0ffbba53eb...`), the same city measured before and after every change. Tests:
`tests/test_bench.py`, `tests/test_unreal_ag16.py`, `tests/assetgen/test_ag_scene.py` (and
the Unreal tests updated); results `docs/progress/AG16/`.

- **The benchmark** (`citygen unreal BUILD UPROJECT --bench` or `--bench-only`;
  `citygen/bench.py`, the driver `UCityGenBench` in the play plugin): a fixed route from the
  build alone (sidewalk walks in the three districts with the most stage 2 actors, a drive
  at street level along the lanes, a flight at 150 m across the city, a teleport back),
  each path started by a teleport and a wait for its cells (a load), in a standalone game
  process (`-game`) at 2560 x 1440 (windowed fullscreen, kept DPI-aware), by day and night,
  native and at a 67% screen percentage with TSR, after warm-up flights by day and night.
  Every frame's frame, game, render, RHI and GPU times, draw calls, streaming state, VRAM
  and RAM, and the engine's CSV profile beside them (Nanite root pages, the GPU's passes);
  per pass and part of the route p50, p95, p99 and max, the thread that sets the frame,
  hitches over 50 and 100 ms, frames not streamed around the player, memory and the loads;
  over three runs the median and the spread; JSON, a table, frame-time graphs and the last
  run's screenshot of each segment start in `docs/progress/AG16/bench/<city>/<label>`.
  `bench.side_by_side` pairs two benchmarks' shots. While a run plays the CPU other
  processes take is sampled every 30 s (`others.json`), and a run whose game or render
  thread median is 1.5 times the fastest run's at the same GPU time is named under the
  table (`bench.starved`).
- **Before** (`bench/delta_megacity/before`): the median frame 8 to 13 ms walking and
  flying, 18 to 20 ms driving, the 95th percentile 27 to 49 ms everywhere, 53 to 61 frames
  over 100 ms a pass, always the game thread; the GPU's p95 7 to 12 ms. The slow frames
  waited 13 ms on physics (bodies made and dropped as cells streamed) and spent 4 ms
  loading: 54,000 to 57,000 of the city's 73,772 actors were loaded at once with the 1,500 m
  range, each its own package in an uncooked game (what play-in-editor and `-game` run).
- **Fixes** (all in the exporter, `docs/unreal_export.md`, "From AG16"; no generator output
  changed):
  - **meshes shared across tiles** (`unreal.share_meshes`): AG2's parts and AG8's signs are
    named by their content, so a node of one name in several tiles' packs is imported once;
    53,911 distinct Nanite meshes to 44,667 (root pages 52,224 to 43,008);
  - **records as components** (`unreal.group_actors`): an entry's instanced parts on its
    own actor (else a group actor), a building's street front on the building's actor, a
    tile's signs, street pieces, water pieces and ground cover on one group actor per kind
    and 64 m cell (an entry with instanced parts of its own, AG12's riprap banks, keeps
    its own actor); 73,772 actors to 13,644, the components as they were; the group
    Blueprint's root static in the Blueprint (else its members fail to attach as the level
    loads: 160,000 log lines in a game, far worse than before);
  - **no collision on props no one touches** (awnings, facade AC units, wall lights,
    litter): 39,500 of 71,000 instance bodies;
  - **underwater volumes switched by distance** (the play actor): the engine weighed 660 of
    them against the view every frame by a physics query, 1.3 to 1.5 ms;
  - **the masters read Custom Primitive Data through per-instance custom data**
    (`STAGE2_VERSION` 10): the instanced HLODs carry each building's data per instance, so
    the far city keeps its tints, night schedules and seeds (it was dark and untinted past
    the loading range);
  - **streaming**: World Partition's main cells 128 m and loaded 768 m around the player
    (256 m and 1,500 m): an HLOD actor per main cell, whose components take their render
    state at once when the cell goes;
  - **texture streaming off** in the project (`r.TextureStreaming=0`): the render asset
    streaming manager's per-level work as cells came and went made 36 ms to 2.8 s frames;
    VRAM stayed at 7 GB;
  - **the Nanite pool from the city** (`unreal.nanite_pool_mb`): what its meshes' root pages
    leave of Nanite's 2 GB buffer, 256 to 1,024 MB (Delta 512 MB, 256 before);
  - **the import's memory** (#84): packs imported, saved and let go of 150 at a time,
    meshes loaded again when an actor asks; the first import had held 39 GB committed.
    Offloads take their actors by guid (by label, an actor made again under its key, AG8's
    cables over M15's prototypes, brought the destroyed one back once the collections let
    go of it); an actor whose key gets another class is destroyed and the level saved
    before anything is made (`clear_moved`: destroyed later, some kept their packages and
    came back with the next import); an actor that holds no records any more loses its
    member components (back to the blockout, or without groups over groups); and an entry
    with instanced parts of its own keeps its own actor (Delta's 72 riprap banks had joined
    their tile's water group, so their 26,257 stones were never placed).
- **After** (`bench/delta_megacity/after`, the final code imported over the level, three
  runs): the 95th percentile 8.3 to 12.6 ms walking, 8.9 to 12.0 ms driving and 10.7 to
  12.8 ms flying, by day and night, native and at 67% TSR (each within 0.5 ms over the
  runs), the median 7 to 11 ms: 60 fps everywhere. No moving frame over 100 ms in any
  pass's median run (one run of the night walk at 67% had one; the longest elsewhere
  94 ms); VRAM at most 7.6 GB, RAM 8.5 to 10.2 GB, root pages 43,008, loads 13 to 19 s a
  pass; the frame now set by the render thread or the GPU. An earlier set of three runs,
  before the riprap fix below, gave the same within 0.3 ms. The city looks the same: every
  view before and after side by side in `docs/progress/AG16/before_after/`.
- **Left as they are, measured**: garbage collection (the reachability analysis over every
  object of an uncooked game, 70 to 350 ms about every 40 s while the city streams) is what
  remains of the frames over 100 ms. UE 5.8's experimental async physics bodies and
  incremental garbage collection, no forced collection after a cell streams out and actor
  clustering were tried and left out (no gain, or far worse). An import over an earlier
  level still loads all its actors first (37 GB committed for Delta's). A first launch
  after an import is starved of CPU (the derived data cache, pipeline states, the OS file
  cache); a cooked build carries the derived data. A discarded second set of after runs
  had a night freeze in its run 3 from outside the game (a 1,845 ms frame with 8 ms of
  game-thread work while another process wrote 0.9 GB to the disk); the final set has
  none. A small-city A/B in two fresh projects, grouped and not, draws the same views
  (AG3's fronts included).
- **Budgets** (`assetgen/scene.py`, in `asset_budget` at the end of `assetgen build`, with
  `assets/scene_budget.json`): the city's scene as the exporter makes it (its own manifest:
  actors, components, distinct Nanite meshes, instances, root pages against the pool)
  held per city (25,000 actors, 110,000 components, 52,000 meshes, 3.5 million instances)
  and per 256 m tile (600, 2,500, 2,100, 90,000), about half again over Delta's.
- **Vesper Bay** (imported and benchmarked with one command, `bench/vesper_bay/after`): the
  95th percentile 8.0 to 13.2 ms, the median 6.7 to 11.5 ms walking, driving and flying, by
  day and night, native and at 67% TSR, no frame over 100 ms in the median run, VRAM at most
  7.5 GB; 13,928 actors, 41,969 meshes, 3.1 million instances. Its first run, right after
  the import, was starved of CPU throughout: the render, game and RHI threads about twice
  as slow as in runs 2 and 3 at the same GPU time (render p50 18.4 against 8.8 ms walking by
  day), with half the frames, so every p95 spread reads up to 29 to 45 ms. The game builds
  the meshes' derived data on the CPU's cores while it plays (3,775 lines of waiting for
  static meshes against 693); Delta's first run after its final import did the same
  (render p50 23 to 24 against 9.5 ms). No Defender scan ran meanwhile. Runs 2 and 3 agree
  within 0.2 ms, and the median of three leaves run 1 out.

**Open:**
- Garbage collection's 70 to 350 ms frames, a few a pass: an uncooked game's object count; a
  cooked build (and time-sliced reachability once it is not experimental) is where to cut it.
- The night drive view (`docs/progress/AG16/night_drive/`): the crowns lit by the nearest
  lamps about 5% darker than before (the light pool a review saw go is unchanged, pixel for
  pixel); not timing, grouping, texture streaming, the Nanite pool or the HLODs.
- DLSS, FSR and XeSS (`--upscaler`), later as the scope says; the benchmark already measures
  TSR at 67%.
- Mac = x86: no generator output changed (only `assets/scene_budget.json` is new), so the
  deferred determinism check has nothing of AG16's to compare.

## AG18: hero vehicles (in progress)

**Phase 1 built, waiting for review; phase 3 (game packs) built for 18 vehicles; step A (the kit) done; step B in progress.** Scope 14.19 (Swagnik, 2026-11-10): vehicles designed one by one, not
generated. Everything is in `vehicles/` (the kit `carkit.py`, a script per car in `cars/`,
the brand book `BRANDS.md`, the design brief `BRIEF.md`, `post.py`, the render queue
`blender.sh`); a car's sheet and notes are in `docs/progress/AG18/<car>/`. The concept
references are outside git (`reference/car_concepts/`). No tests: a car is checked by
building it and looking at its sheet. Rebuilt `.blend` and `.glb` files are not committed.

- **The first car, Halcyon Vanta-R** (`vehicles/cars/vanta_r.py`, PR #167): a mid-engined
  wedge, 4.69 x 2.06 x 1.19 m, about 240,000 triangles in 93 objects.
  - Body: nine character lines over twelve stations as a quad cage with edge and vertex
    creases, Catmull-Clark level 3, caps with a light band, frame and flat back at nose and
    tail, recesses and glass insets made in the cage, wheel wells cut with octagonal prisms
    (exact boolean), then split by panel, each panel pulled in 1.2 mm at its open edges,
    given a 14 mm rim and bevelled with weighted normals.
  - Details on the station points: light strips, honeycomb meshes, slats, struts, splitter,
    canards, skirts, diffuser, exhausts, wing, mirrors, arch trims with bolts; details
    projected onto the built body through a BVH (ribbons, lettering in DIN, sensors, pins,
    wiper).
  - Wheels: lathed tires with tread pockets, grooves and sidewall lettering, twin-spoke
    rims, light ring, disc and caliper. Cabin blocked in. A power unit under the rear glass.
  - Materials are procedural (paint flake, dust by height, grime by ambient occlusion,
    carbon weave); the `.glb` carries flat values.
- **The method that worked:** a faceted, triangulated loft looked like papercraft; the
  creased subdivision cage gave taut surfaces with crisp lines. Lessons are in
  `vehicles/README.md`.
- **Brands and roster:** `vehicles/BRANDS.md`: Halcyon, Kestrel Aerodyne, Orrin, Brakk
  Industrial, Aurel, Vex, Tanager, three models each, 21 vehicles with the Vanta-R.
- **The kit** (PR #169, fixes #173): `carkit.py` (palette per car, `Geo`, `build_body` for any
  number of pieces with creases, caps, recesses, glass insets and cutters, the surface
  projector, wheels, the studio, cameras fitted to the silhouette and held inside the cove),
  `--preview` (four views, 8 s), `--sheet` (hero, front, side, back and an optional fifth
  tile composed into one 3840 x 2160 image, about 2 minutes), `blender.sh` (one Blender run
  at a time across sessions, on a lock in `~/.cache/cybergen`).
- **The roster, built 2026-11-10** (PRs #170 to #192): the twenty other vehicles, each by a
  design session of its own working from `vehicles/BRIEF.md`, three sessions at a time, the
  first model of a brand setting its cues and the later two repeating them. 72,000 to
  501,000 triangles a vehicle, 5.1 million in all. Wheeled and hovering (Kestrel's three and
  Aurel's Zenith have no wheels), exposed wheels (Brakk, Vex), hubless ring wheels (Vex
  Halo), bodies with gaps through them (Vex, Orrin Aria), opened doors modelled (Orrin
  Pebble, Tanager Cab and Porter).
- **The line-up** (PR #191, `vehicles/lineup.py`): every car built once to a cached .blend
  outside the repo, appended into one scene by brand, `docs/progress/AG18/lineup.jpg`, about
  1.5 minutes.
- **What the designers found** (each car's README, "Kit wishes"; folded into scope 14.19's
  improvements as item 14): glass that mirrors the top light when it leans or faces the sky
  (several cars carry a low-IOR coated glass and unlink lights from glass), brand helpers
  copied into three scripts each, no cabin light, emissive strengths and coat strength not
  in the palette, no nearest-point projection, wheel builder without tread styles or a ring
  wheel, panel edges that move under subdivision. Show colors cluster (three blues, three
  purples, two olives) because cars were designed in parallel; color is not part of a brand.
- **Improvements and the plan for them:** scope 14.19.

### Phase 3: game packs (built 2026-11-11)

Scope steps F and G, for the 18 vehicles other than Vex. `vehicles/game.py` (run through
`blender.sh`: `vehicles/blender.sh vehicles/game.py --car NAME [--docs]`) turns a car's
script, unchanged, into a pack in `~/.cache/cybergen/vehicles/game/<car>/` (never in git);
`--docs` writes the proof `game.jpg` and `game_report.json` into `docs/progress/AG18/<car>/`.
The format is the contract in [`vehicles/GAME.md`](../vehicles/GAME.md).

- **PR #194, the tool and three pilots** (vanta_r, kestrel_dart, brakk_hauler): nodes
  `body`, `glass`, `wheel_<tag>`, `brake_<tag>` with pivots on the axles; body (4096) and
  wheels (2048) atlases of five textures each, the paint a mask so any color can be set;
  four LODs, 4 to 12 convex hulls, `pack.json`; the checks. Blender 5.2's UV packer collapses
  every island when one has no area, so the tool packs its own (a skyline packer).
- **PR #196, batch 1** (Halcyon, Orrin, Aurel): faces seen better from behind turned
  round, glass parameters from the material most of it wears, no collapse of glass, lamps or
  wheels, thin islands to 2 texels and islands under lettering at up to twice the density,
  baked detail grown into the island margins, cabin-only emitters clipped.
- **PR #198, batch 2** (clean LODs, hover cars, Brakk trucks): small parts and the cabin
  left out first, coplanar faces merged, one collapse with a floor per piece and lamp, UVs
  and shading normals laid on from LOD0 island by island; check `lod_fidelity`;
  `--keep-work` then `--lods-only` for the LODs in seconds; the proof's studio as the car's
  script sets it up.
- **PR #199, batch 3** (LOD3, the Mule, Tanager, every car on the final tool): size class
  (large from 55 m2 of exterior: LOD3 8,000 triangles and a 240 px/m texel floor, else 5,000
  and 300); LOD3 leaves out the unseen, small loose and floating parts, welds panels,
  replaces wrecked parts by convex hulls and makes each wheel anew with a rim face baked for
  it; wheel twins by translation or mirror share texels (the Mule's six wheels pack as two).

| Car | Original | LOD0 / LOD1 / LOD2 / LOD3 | Size class | Pack | Checks |
|---|---|---|---|---|---|
| vanta_r | 240,286 | 118,974 / 59,992 / 19,800 / 5,107 | standard | 32.9 MB | 8 of 8 |
| halcyon_sable | 250,465 | 136,232 / 59,994 / 19,956 / 5,083 | standard | 33.8 MB | 8 of 8 |
| halcyon_ridge | 223,779 | 132,317 / 59,986 / 20,145 / 5,162 | standard | 34.5 MB | 7 of 8 (`uv_overlap` 0.00515 against 0.005) |
| kestrel_dart | 72,340 | 52,746 / 31,644 / 19,549 / 5,420 | standard | 26.2 MB | 8 of 8 |
| kestrel_meridian | 90,334 | 61,929 / 37,156 / 19,897 / 5,351 | standard | 27.1 MB | 7 of 8 (`lod_fidelity`: LOD3 normal p95 41.7 against 40, texture share 0.0402 against 0.04) |
| kestrel_atlas | 151,203 | 87,139 / 52,282 / 20,080 / 8,215 | large | 34.9 MB | 8 of 8 |
| orrin_lumen | 293,582 | 147,405 / 59,995 / 19,869 / 5,058 | standard | 31.4 MB | 8 of 8 |
| orrin_pebble | 266,030 | 145,410 / 59,992 / 19,803 / 5,037 | standard | 32.1 MB | 8 of 8 |
| orrin_aria | 501,460 | 145,601 / 59,999 / 20,221 / 5,121 | standard | 35.9 MB | 8 of 8 |
| brakk_hauler | 230,460 | 123,501 / 59,990 / 20,196 / 8,216 | large | 40.5 MB | 7 of 8 (`lod_fidelity`: LOD1 normal p95 12.39 against 12) |
| brakk_bastion | 269,389 | 145,477 / 59,997 / 20,168 / 8,078 | large | 41.3 MB | 8 of 8 |
| brakk_mule | 364,552 | 145,809 / 59,993 / 20,527 / 8,104 | large | 51.1 MB | 8 of 8 |
| aurel_prelate | 215,832 | 104,384 / 59,991 / 20,246 / 5,103 | standard | 28.9 MB | 8 of 8 |
| aurel_regent | 228,554 | 110,611 / 59,991 / 20,593 / 5,137 | standard | 27.9 MB | 8 of 8 |
| aurel_zenith | 129,135 | 72,511 / 43,503 / 20,290 / 5,116 | standard | 20.2 MB | 8 of 8 |
| tanager_mino | 223,689 | 122,326 / 59,990 / 19,864 / 4,896 | standard | 31.7 MB | 8 of 8 |
| tanager_cab | 285,996 | 140,079 / 59,989 / 20,172 / 8,191 | large | 33.5 MB | 8 of 8 |
| tanager_porter | 314,760 | 149,066 / 59,992 / 20,535 / 8,323 | large | 34.2 MB | 8 of 8 |

The tool's main ideas:
- **No hints from the car:** wheels, glass, paint channels and what to bake down found by
  rules on the built objects; fix the tool, not the car.
- **Detail baked, silhouette kept:** flat relief, lettering and dense arrays baked onto the
  surface under them, dense tires rebuilt as lathes, faces nothing sees removed, over budget
  a collapse of every part alike but glass, lamps and wheels.
- **Color as a parameter:** no paint hue baked; a mask of three paint channels and a shade
  recolors the car in the engine.
- **LODs that shade as LOD0:** every LOD takes its UVs and shading normals from LOD0, island
  by island, and is measured against it (`lod_fidelity`).
- **Proof beside the original:** the pack alone, rendered from its files in the car's own
  studio next to the procedural original, a recolored copy, the textures and the LODs.

### The packs in Unreal (2026-11-11)

The exporter takes the packs (`citygen/unreal_vehicles.py`; `docs/unreal_export.md`,
"AG18's vehicles"): a library imported once a project under `/Game/CityGen/Vehicles/<car>`
(per part a static mesh with the pack's four LODs as engine LODs, no Nanite, the hulls as the
body's collision; `M_CgVehicle` with the contract's albedo, three paint colors in per-instance
custom data, clear coat, flake and emission by Night; `M_CgVehicleGlass` thin translucent,
`M_CgVehicleGlassDark` from `opaque_from_lod`), placed by contribution entries of kind
`vehicles` (car, transform, paint, steer, citygen id; one instanced component per model and
part), checked by `citygen unreal --check-vehicles`. Seven packs (Vanta-R, Mule, Dart, Mino,
Prelate, Aria, Ridge) in a line-up of their own in their show colors and two other paint sets,
each LOD forced, a wheel spun and steered, traces onto every body, by day and night:
[`docs/progress/AG18/unreal`](progress/AG18/unreal). What the engine showed (in `GAME.md`,
"In an engine"): LOD0 bodies without tangents (Unreal computes them), UVs to import at full
precision, thick glass drawn only from its outer sheet and tinted twice, no glass shadows, and
LOD3's hull stand-ins without a material (fixed in `game.py`; the two Aurels remade with
`--lods-only`; the other packs are stale by `game.py`'s hash only, their content the same).

Open: the three marginal failures above (recorded, not fixed); LOD3 details still crude up
close (a winch drum, small rims and grilles); bake faults on kestrel_meridian's louvre and
aurel_zenith's grille. The three Vex vehicles are to be
redesigned (Swagnik, 2026-11-10) and have no packs.

### Step H: parked in the cities (2026-11-11)

A stage of its own, `assetgen/parked/` (`assetgen vehicles BUILD [--spec S]`, and in
`assetgen build` after the props, `--no-vehicles`; tests `tests/assetgen/test_ag_vehicles.py`),
outside the props package so that AG8's code hash, its packs, contributions and goldens stay
as they were:

- **Which model** (`parked/table.py`): a row of relative weights per district archetype, each
  scaled by the district's wealth $w$ and danger $d$ (M11's) through the model's class:
  luxury (the Aurels, Halcyon Sable and Vanta-R, Orrin Aria) $(0.2 + 1.6w)(1.25 - d)$,
  upscale (Halcyon Ridge, Orrin Lumen and Pebble) $(0.5 + w)(1.2 - 0.5d)$, everyday (the
  Tanagers) $1.5 - 0.8w$, work (the Brakks) $0.7 + 0.6d$, hover (the Kestrels)
  $(0.3 + w)(1.1 - 0.5d)$. Aurel and Halcyon where it is wealthy and safe, Tanager everywhere,
  Brakk in the port (its Bastion where it is dangerous), Orrin in the clean modern districts,
  Kestrel a few percent (most at the spaceport). The rows:

  | Archetype | Aurel P/R/Z | Halcyon V/S/R | Orrin L/P/A | Tanager M/C/P | Brakk H/B/M | Kestrel D/M/A |
  |---|---|---|---|---|---|---|
  | corporate_core | 5 6 3 | 2 5 4 | 9 5 2 | 6 10 3 | 1 2 1 | 1 1.5 0 |
  | midtown_mixed | 2 2 1 | 1 3 4 | 7 6 1 | 12 9 6 | 2 1 1 | 0.5 1 0.5 |
  | transit_hub | 1 2 1 | 1 2 2 | 6 5 1 | 10 14 7 | 2 1 2 | 0.5 1 0.5 |
  | residential_heights | 3 2 1 | 1 4 6 | 8 7 1 | 11 3 3 | 2 1 0 | 0.5 1 0 |
  | research_campus | 2 1 1 | 1 3 5 | 10 9 2 | 8 3 4 | 2 1 1 | 1 1 0.5 |
  | entertainment_market | 1 2 1 | 3 3 2 | 3 3 2 | 12 10 6 | 2 2 1 | 1 0.5 0 |
  | old_town | 1 1 0 | 0.5 1 1 | 2 4 0 | 16 6 8 | 4 2 2 | 0 0 0 |
  | megablock_residential | 0.5 0.5 0 | 0.5 1 1 | 2 4 0 | 16 7 7 | 4 3 2 | 0 0.5 0 |
  | industrial_port | 0 0 0 | 0 0.5 2 | 1 1 0 | 8 2 10 | 12 4 12 | 0 0 1.5 |
  | spaceport | 1 1 2 | 1 1 3 | 3 2 1 | 6 6 6 | 6 3 5 | 3 3 4 |

  The asset spec's `vehicles.weights` multiplies a model everywhere (0 leaves it out). The
  district's weights put the models in a weighted order by a hash of the car's id
  (Efraimidis and Spirakis' keys $u^{1/w}$); the car takes the first that fits.
- **What fits** (`parked/place.py`), curb by curb in order along the road: the pack's plan box
  (`dimensions`, mirrors included) on its own road's carriageway and bend faces of M22's
  pavement map (so off the curbs, sidewalks, medians and every junction) but for 0.1 m, on no
  crosswalk, 0.5 m from every car placed before it, and not the fourth of one model in a row;
  none fits: left out, with the reason its smallest candidate failed on. AG14's rules
  (`asset_clash`) leave parked vehicles' footprints to this stage (they stand on a
  carriageway by design); the stage's own check measures them.
- **Paint** (`table.paint`): color is never a brand's, so the palette is the car's role's
  (luxury, sport, private, fleet, work) with the district's colors added (neon in the
  entertainment market, faded tones in the old town, deep blues, wines and teals in the corporate core);
  primary by hash, secondary the primary, a dark trim or a second color, accent from a short
  list; drawn again while the car before it on the curb is the same model in the same color.
- **Hover cars parked** are set down: the pack's lowest point (pods or skids) on the asphalt,
  not left out of curb parking. Cars on wheels stand 5 cm over the model's height, on AG7's
  asphalt.
- **Outputs**: `unreal_contribution.vehicles.json` (a placement entry per tile,
  `vehicles.parked.<tile>`, replacing `prop.parked_vehicle.<tile>`; its `library` and `cars`),
  `vehicles_report.json/.txt` (checks `vehicles_coverage`, `vehicles_clear` measured again
  from scratch, `vehicles_variety` (a run of one model along a curb at most 3, no neighbors of
  one model in one color, four models or more in a city of 40 parked cars), `vehicles_replaces`,
  `vehicles_library`).
- **The library** (`parked/library.py`): the spec's `vehicles.library`, `$ASSETGEN_VEHICLES`
  (`off` for none), `$CITYGEN_VEHICLES`, the packs' cache; a pack whose four LOD files are
  there, never the Vex. Without one, or with `vehicles.parked: variants`, the stage writes
  nothing and takes away what an earlier run left: AG8's variants, exactly as before.
  `tests/conftest.py` turns the library off for every test, so no test reads the machine's
  packs; the spec's new `vehicles` is left out of its dump while unset (`exclude_if`), so no
  spec hash moves. No golden moved.
- **Exporter**: the stage 2 entries a placement replaces are left out of stage 2
  (`unreal_vehicles.without_replaced`), and the placements' own library is used when neither
  `--vehicles` nor `$CITYGEN_VEHICLES` names one (`named_library`). **AG16's scene count**
  takes a placement's actor, components and instances (`scene.count`, the city's
  `vehicles`). **Previews**: `assetgen materials preview` draws the vehicles from their packs
  (LOD2 near, LOD3 from above) through the paint mask, recolored per car, in place of AG8's
  variants.

Vesper Bay (its parked cars are all on the Corporate Core's streets): 912 parked cars, all 912
placed as 17 models (Orrin Lumen 136, Aurel Regent 109, Orrin Pebble 101, Halcyon Sable 94,
Aurel Prelate 83, Tanager Cab 76, Halcyon Ridge 66, Aurel Zenith 60, Tanager Mino 48, Vanta-R
36, Orrin Aria 22, Tanager Porter 22, Brakk Bastion 16, Kestrel Meridian 16, Kestrel Dart 10,
Brakk Mule 9, Brakk Hauler 8; the Kestrel Atlas has no weight there), 86 hover cars set down,
54 primary colors, the longest run of one model along a curb 3. In the scene: the 22 placement
actors replace AG8's 22 parked car actors (13,943 actors as before), 1,528 instanced
components (AG8's 211 go: 71,567 to 72,884), 5,930 part instances (AG8's 912 go), 12 fewer
distinct Nanite meshes (AG8's variants; the vehicles' 104 meshes are not Nanite), 114.8 million
triangles at LOD0 (5.1 million at LOD3); every city and tile budget kept. Proof in Blender and
Unreal: [`docs/progress/AG18/city`](progress/AG18/city/README.md).

**Step A, the kit** (2026-11-12; scope 14.19's improvements 3, 13 and 14). Nothing here
changes a car: every script builds what it built before (below).

- **Looks** (`carkit.py`: `wear`, `clay_material`, `zebra_material`, `render_turntable`):
  `--clay` renders the preview's four views with every part in one matte clay; `--zebra` the
  same views with an emission material that is black or white by the angle of the reflected
  view about the car's long axis (60 pairs round the turn; about the cross axis for views
  along the car), so stripes flow over a fair surface and wobble, pinch or break over a
  coarse cage; `--turntable [N]` N views round the car at one distance as one image and a
  looping GIF, in either look. Light linking a car set up is lifted while a look is worn.
- **Checks** (`vehicles/carcheck.py`, `--check`, `K.check()`; `check.json`): on the car as
  built, each `ok`, `look` or `fail`.
  - `tires`: each tire's nearest point of anything that is not its own wheel (`fail` under
    4 mm, `look` under 25 mm), the front pair turned about its upright axis in 5 degree
    steps until it touches (`look` under 20 degrees), each tire's foot on the ground;
  - `ground`: the lowest point of everything that is not a wheel;
  - `symmetry`: every object's mirror image in y = 0 against the car (3 mm; tires 20 mm);
  - `panels`: edges of `build_body`'s panels with nothing within two gaps and 5 mm (open;
    `fail` on a closed hull), and holes a cutter leaves inside one panel;
  - `through`: cabin parts with points that see the open air in a quarter of 40 directions
    with everything that is not cabin in the way (a first version by the nearest panel's
    normal was fooled by panels built inside out and by open liners);
  - `triangles`: 400,000 for a design mesh.
  `K.meant(check, *names)` in a script marks a finding as meant.
- **What the design sessions asked** (all opt-in, the defaults as before): palette keys for
  a coated glass (`glass_ior`), light strengths, the carbon's coat and the floor; finishes
  `lacquer` and `skin` and a fourth number for the specular level; `glass()`; studio hooks
  (`unlit` by light linking, `cabin_light`, `after_studio`, the table `LIGHTS`); view hooks
  (`on_view`) and `Group` for opening parts with a pose per view; `center` and `ortho`
  views; several small tiles on a sheet; a nearest-point projector (`snap`) with `strip`,
  `spline`, `rib`, `plate`, `chine`, `walk`, `flutes`, `bolt_row`; `Geo.ring`, `cyl`, `pipe`,
  `prism_on`, `lathe` about any axis and `honeycomb` on any plane; fonts by name, a
  baseline, lettering on the nose and tail, a log line when a word is not laid; a tolerance
  for rays that slip through a panel gap; tread styles and a car's own rim builder;
  cutters that drop their faces; `built_at` and `solve_stations` for where subdivision
  builds an edge; `arch_bolts` sizes. A module per brand in `vehicles/brands/` holds the
  helpers its three scripts each carry; the cars keep their own copies until a step edits
  them.
- **Not done** of improvement 14: a blend (fillet) between body pieces, a ring (hubless)
  wheel (the Vex Halo's, to be redesigned), a flat cap that holds a glass panel or steps
  back, pole closure as a cap kind, glass frames on one-quad panes, rims that follow a
  cutter's wall, an `under` view lit by the floor.
- **Tools**: `vehicles/survey.py` (checks and renders on every non-Vex car, `--docs` into
  `docs/progress/AG18/`, `--sign` and `--compare`), `vehicles/signature.py` (a fingerprint
  of what a script builds: every object's vertices to 0.01 mm and polygons, every
  material's node tree, the studio's lights and light linking, the sheet's cameras).
- **The cars are as they were**: all 21 scripts (the Vex too) signed on main and on this
  branch give the same fingerprints, so no sheet and no pack moves. `packs.json` still names
  the old `carkit.py` hash for every pack (`packs.py status` says so).

What the survey found on the 18 cars ([`checks.md`](progress/AG18/checks.md) has every row):

- **Tires.** No wheel well has room to steer: the front wheels of every car with wells
  touch them within 5 degrees (the Aurels at 5 to 10); only the Bastion and the Mule, with
  exposed wheels, reach 20. Tires in the body: Orrin Aria (front tire in `body.front`),
  Pebble and Lumen (0 to 2.8 mm to their wells), the three Tanagers (0 to 1.4 mm to the
  bumper guards or the cabin's tub), the Prelate's and Regent's rear tires 0.1 mm from the
  cabin's tub, the Sable 4.8 mm. The Tanagers' and the Pebble's tires stand 7 mm into the
  floor (their flat contact patch).
- **Ground.** Nothing under the floor; the lowest are the Vanta-R (95 mm) and the Sable
  (100 mm); hover cars float 270 to 374 mm.
- **Symmetry.** Beyond what is meant (steering wheels, wipers, masts, cargo, lettering, the
  taxi's and the van's open doors), `build_body`'s glass trim frames are not mirrored at
  their corners by 4 to 14 mm (Vanta-R, Sable, Ridge, Prelate, Regent), and their faces
  point into the car: a kit fault for step B's glass.
- **Panels.** No torn panel. The only open edges on closed hulls are the Cab's and the
  Porter's doorways (their doors are slid open). Cutter holes inside a panel are the Orrins'
  lids (meant).
- **Cabin parts in the open.** The cabin's tub shows in the wheel wells or under the floor
  on 10 cars (most of it on the Hauler, 41%, and the Atlas, 35%), door cards by the Cab's
  and the Porter's open doorways, the Porter's liner past its brow.
- **Triangles.** The Aria is over (501,460); the others 72,340 to 364,552.
- **Zebra and clay.** The smooth cars are fair where they should be: the Lumen and the
  Pebble flow evenly, with bull's-eyes at the Lumen's nose and tail corners and poles at the
  Pebble's ends; the Aurels' flanks are even while their hoods and decks pinch toward the
  nose and tail; the Halcyons break cleanly at their creases and are busy over the front
  fenders where soft creases die; the Kestrels, Brakks and Tanagers are plates, and read so.

**The packs' small faults** (2026-11-12): what phase 3's first run left, fixed in
`vehicles/game.py` and the importer, never in a car's script.

- **Far LODs.**
  - A small closed solid the collapse leaves open (a flute or a bolt folded into a sliver
    showing its dark inside, though every point of it is near the solid) is a wreck:
    a hull or gone (the Prelate's shards along the sill, the Meridian's nose).
  - The small wrecked parts of one piece fare alike: hulls for all when the budget has
    room for all, else none.
  - A piece of six loose parts or more, half of them wrecked, that is one convex shape as a
    whole and whose parts fill 35% of that hull becomes one hull of 96 corners (the Atlas's
    winch cable is 22 separate rings, each collapsed to a crumpled ring: now a cylinder). A
    first version without the fill rule made one dark wedge of six panels round the Cab's
    nose.
  - A large wreck's hull is tried with 96 corners after 26.
  - A stand-in hull's face keeps its own normal where LOD0's under its corner is more than
    30 degrees off it (a rib's flank under a hull laid over a row of ribs shaded the whole
    face askew).
  - Far opaque glass that cannot stay whole is merged at 4, 7, 11, then 16 degrees whatever
    its shading, every kept corner where LOD0 had it; unsubdivided it came out wavy and off
    its frame (the Aurels' canopies).
  - A LOD short of its fidelity limits is made again with the pieces that carry most of
    the area off LOD0's normals given 2.5 times their triangles (the Hauler's LOD1: its
    springs, axles and chassis rails, 12.39 to about 9 degrees). Giving the wheels'
    triangles to the body, tried first, changed nothing.
  - A far LOD collapsed at a ratio under 3% is starved, and is prepared again with larger
    small parts left out (the Cab, below).
- **Bakes.**
  - Every part is cut into triangles before the bakes, and a collapsed part's shading
    normals are weighted by face area: the Mule's white streak was a collapsed flat panel
    whose corner normals leaned toward its neighbors, bent back by the normal map, its
    triangles showing as a glossy zigzag (triangulating alone moved the zigzag; the
    weighted normals removed it).
  - A face over 20 cm2 that no ray left is looked at again from 13 points along 600
    directions before it is removed, and kept in the gaps class (weight 0.35): the back of
    the Meridian's pod vent, seen only between its louvres, had been removed, and the vent
    showed black and the pod's inside. At full exterior weight the faces kept took the
    Mule's texel density under its floor.
  - On a vehicle with no wheels a face under 0.5 m that only rays going down leave is
    underside: the Zenith's belly (15.5 m2) had full exterior density.
  - Fine relief (parts under 4 texels wide at the texel floor) stays as geometry at LOD0,
    over its baked image, when LOD0 is under budget with nothing shed, and is left out
    from LOD1; relief too small for any image (under 8 texels long) is LOD0 geometry only.
    The Zenith's nose flutes came out as a beat pattern and its 12 mm lettering as dots at
    any density its atlas could give (the texel boost for relief is spread over the whole
    panels the relief lies on, 23 m2; sending it to the islands under fine relief alone,
    also added, still left 6.6 m2).
  - The unwrap's retry for islands lying over themselves has a third and a fourth, smaller
    angle, and what still lies over itself then is laid flat face by face (the Ridge's
    overlap, 0.52% of the texels against a limit of 0.5%, is at the rear of its roof:
    layers that face one way and meet at a vertex, which no smaller angle parted: 0.49%
    after the third, 0.50% after the fourth).
- **Parked and shut.** A pack is built with `CYBERGEN_SHUT=1` (and the Cab's own
  `CAB_SHUT`, `SHUT_ENV`): the taxi's sliding door is closed. Its fold-out step is still
  out (the script draws it either way).
- **Unreal: glass from inside the cabin.** The glass master left out the inner sheet (from
  outside it is the far side's glass, drawn in triangle order over the near one), and from
  the seats the outer sheets face away, so there was no glass. The inner sheet is now drawn
  while the eye is inside the glass's box taken down to the car's floor (`glass_box` in a
  car's record, read from the pack's LOD0; `CabinCenter`, `CabinHalf`; `VEHICLE_VERSION`
  7); `--check-vehicles` shoots each car from inside its cabin (`cabin_<car>`).
- `CYBERGEN_GAME_DEBUG=1` logs every far LOD wreck and what became of it.

Nine packs rebuilt, every check passing on each (the proofs and reports in each car's
folder):

| Pack | Triangles LOD0 to LOD3 | Class | Texels px/m (5th percentile) | LOD3 against its limits (normal, bent, texture) | What was wrong |
|---|---|---|---|---|---|
| aurel_prelate | 114,891, 59,994, 20,261, 4,823 | standard | 428 | 9.5 of 40 degrees, 0.022 of 0.10, 0.0144 of 0.04 | dark shards along the sill and wavy glass at LOD3 |
| aurel_regent | 121,393, 59,994, 20,012, 5,137 | standard | 342 | 12.5 of 40 degrees, 0.027 of 0.10, 0.0104 of 0.04 | the Prelate's far LOD faults (not listed; rebuilt with it) |
| aurel_zenith | 80,187, 48,112, 20,300, 4,760 | standard | 329 | 19.4 of 40 degrees, 0.043 of 0.10, 0.0098 of 0.04 | grille as a beat pattern, 12 mm lettering as dots |
| brakk_hauler | 124,699, 58,271, 20,052, 8,226 | large | 320 | 15.3 of 40 degrees, 0.015 of 0.10, 0.0026 of 0.04 | `lod_fidelity`: LOD1 12.39 degrees against 12 (now 8.9) |
| brakk_mule | 146,089, 59,994, 20,521, 8,116 | large | 243 | 13.4 of 40 degrees, 0.015 of 0.10, 0.0069 of 0.04 | a white streak on the cab's front quarter |
| halcyon_ridge | 133,443, 59,992, 20,172, 5,099 | standard | 371 | 24.5 of 40 degrees, 0.048 of 0.10, 0.0073 of 0.04 | `uv_overlap` 0.52% against 0.5% (now 0.005%) |
| kestrel_atlas | 101,852, 59,999, 20,122, 8,120 | large | 317 | 37.3 of 40 degrees, 0.080 of 0.10, 0.0298 of 0.04 | winch drum crumpled at LOD3 |
| kestrel_meridian | 63,539, 38,119, 19,997, 5,079 | standard | 360 | 31.0 of 40 degrees, 0.065 of 0.10, 0.0397 of 0.04 | `lod_fidelity`: LOD3 41.7 degrees against 40; pod vent baked black |
| tanager_cab | 144,473, 59,991, 20,411, 4,982 | standard | 440 | 16.5 of 40 degrees, 0.030 of 0.10, 0.0165 of 0.04 | parked with its sliding door open |

- The Cab shut is no longer a large vehicle (its cabin, seen through the open doorway, had
  counted as exterior: 36 m2 now, under the 55 m2 of the large class), so its LOD3 is 5,000
  triangles, not 8,000. At that budget the collapse was starved (a ratio of 1.8%) and tore
  the panels apart at the front door's shut line; a starved far LOD is now prepared again
  with the small parts left out up to three times the size. Welding the panels across their
  gaps (3 mm for 1.5), tried first, took the LOD over its budget.
- By a hair, on the passing side: the Meridian's LOD3 texture share (0.0397 of 0.04), the
  Atlas's LOD3 normals (37.3 of 40 degrees), the Mule's texel density (243 px/m over a
  floor of 240).
- The Zenith's far LOD shows its skirt as a plain band of light: its flutes go as a row at
  LOD3 (the budget has no room for a hull each).
- The Cab's fold-out step is still out (its script draws it either way).
- The other nine packs (Vanta-R, Sable, Dart, Lumen, Pebble, Aria, Bastion, Mino, Porter)
  are as first built; they pass their checks and take these rules when they are next
  rebuilt (a hover car's belly then counts as underside, fine relief stays as geometry at
  LOD0). One of them, the Dart, was built with the new rules into a scratch folder to see:
  every check passes (its LOD3 texture share 0.0388 of 0.04).
- All 18 packs are published again as the release `vehicle-packs-2026-11-12b`
  (`vehicles/packs.json`; the release of the first run is left as it was, for older
  commits).

Next: the design improvements B to E.

The roster with sizes and sheets: [`docs/progress/AG18/README.md`](progress/AG18/README.md).

**Step B, lamps, cut lines and glass** (in progress, 2026-11-12; scope 14.19's improvements
1, 2 and 6, glass). The kit first, then the cars; the Vanta-R is the first car, the other
twenty build exactly as before (`survey.py --sign` and `--compare`: every car but the
Vanta-R the same).

- **Cutters on the uncut hull** (`build_body(cutters=fn)`): the function is called once the
  cage stands, subdivided and uncut, with `on_body()`, `snap()` and `trace()` seeing that
  hull, so cutters are laid on the surface as it will be built, and returns the list.
  `groove()` is a blade through the skin along a traced path: with its defaults a shut line
  (0.6 mm and twice the body's gap; 4 mm on the Vanta-R's 1.75 mm gap), closed an outline (a
  flush handle, a flap), 25 to 40 mm wide a light channel (width and depth may vary along
  the path, `up` fixes the way out, `round` cuts its corners round first, sections that
  would still fold are dropped). `pocket()` pushes an outline straight in to a flat floor
  (a lamp housing, a handle recess, a slot) and returns where its skin and floor are.
  `trace()`, `chaikin()`, `rounded()`, `ngon()` draw the paths.
- **Skin panels**: a cutter `(g, housing, "skin", P)` keeps its cut faces as the housing and
  makes the skin it took away a panel `P` with the gap all round (the hull intersected with
  the cutter, its cut faces dropped): a lens over its housing, a flap over its recess.
  `"cover"` drops the cut faces.
- **Lamps** (`Lamp`): the inside of a lamp by material (housing, chrome, clear glass,
  frosted optic, lit): projector modules (bezel, barrel, a convex lens, the emitter),
  faceted reflector cups, rows of LEDs in cups, light guides in a frosted sleeve, lit bars,
  fins. Lenses (`lens()`, `lens_clear`, `lens_smoke`, `lens_red`, `lens_amber`) let a shadow
  through, tinted, so what is behind them is lit.
- **Glass**: `glass` modes `"frame"` (a trim frame made on the left half before the mirror:
  the same on both sides and facing out, step A's finding on the old frames) and `"frit"`
  (the frame as part of the glass, no gap, the glass's thickness, in `frit`); frit panes and
  their border sharp at their rims. `wiper()`: a boss, a tapered arm, a yoke and a blade
  lying on the glass.
- **Even cap bands** (`even=True`): a mouth's or tail's band one width all round, square to
  the lip, where the old band narrowed past the cap's center.
- **Lazy materials** (`need()`, `LAZY`): the new materials are made only when a car names
  one, so a car that uses none builds the same materials as before.
- **Checks**: a body piece keeps the paths of its cuts (`Body.cuts`), and the panel check
  takes an edge along one for a cut, not an open edge.
- **Game packs**: lenses and light guide sleeves (`lens...`, `optic`) are left out of the
  pack (`game.LENS_MATS`), so the lamp behind them is the surface baked and drawn and its
  emitters light the emissive texture; a pack is opaque but for its glass.
- **Vanta-R** (`docs/progress/AG18/vanta_r/`): a front channel 38 by 55 mm in the band under
  the lip under a clear lens, a guide and three projectors; a channel round the whole tail
  under a red lens, a guide and ribs; the door handles and charge flaps cut, the slots over
  the wheels pockets; 3.5 mm shut lines; frit on the side and rear panes, the windshield on a
  mirrored gloss frame (frit there showed shards of reflection where its top rows curve into
  the roof crease); a wiper; 58 mm even bands. 304,992 triangles (240,286). Checks: panels
  ok, no cabin part in the open, tires and symmetry `look` as before (the lightband 4.5 mm,
  the wiper by design). Pack rebuilt, every check passing: 145,912, 59,990, 19,956, 4,756
  triangles, standard class, texels 428 px/m (5th percentile), LOD3 22.6 of 40 degrees,
  0.043 of 0.10 bent, 0.0076 of 0.04 texture. All 18 packs published as
  `vehicle-packs-2026-11-12c` (the Vanta-R's the only new one).
- **Found on the way**: a wide channel turning a corner tighter than its width folds and
  breaks the boolean (the whole hull came out empty); the groove now drops such sections,
  and `round` avoids them. A rounded path snapped onto the hull can jump to a mouth's inner
  frame: the Vanta-R's front channel is not rounded.
- **Kestrel Dart** (`docs/progress/AG18/kestrel_dart/`, the Kestrel pilot, now on
  `vehicles/brands/kestrel.py`): the nose's four lit cells in a slot cut 42 mm in under a
  clear lens flush in the facet, set back between bright dividers; the chine's knife edge cut
  away at the prow (0.76 m) and the stern (0.27 m) into channels under clear and red lenses
  that keep the edge's shape, lit cores and bright liners inside; the stern bar a channel
  under a red lens with a red core and ribs, narrowing with the band past the mouth's middle;
  the keel blade's foot a lamp channel with a guide in a sleeve over a reflector under a clear
  lens; vanes set back in the thruster slots; the shoulder groove, door release and charge
  flap cut; 3.5 mm shut lines; frit on every pane; the cabin tub off the nose (48 mm out to
  4.5). 112,558 triangles (72,340). Checks as before or better: panels ok, symmetry `look`
  (the cabin's yoke and screens, the fin code), the floor's front 4.5 mm in the open; the
  maker's name on the stern laid on its band (it floated, the band mirrored a ghost of it).
  Pack rebuilt, every check passing: 74,391, 44,633, 19,921, 5,101 triangles, standard
  class, texels 372 px/m (5th percentile), LOD3 32.6 of 40 degrees, 0.072 of 0.10 bent,
  0.039 of 0.04 texture. Not published.
- **Orrin Lumen** (`docs/progress/AG18/orrin_lumen/`, the Orrin pilot, now on
  `vehicles/brands/orrin.py`): each light ribbon a channel cut along the widest line round
  its end, 17 mm wide and drawn out to its tips, 10 to 16 mm deep, a light guide's lit face
  under a flush lens of its own (clear in front; red behind over 24 mm cells), the pebbles
  kept on the poles; the door pulls crescent recesses, round charge flaps cut inside the
  port rings, 3.5 mm shut lines; the crescent slots' outlines told to the checks (six cutter
  holes before, none now); the canopy keeps its frameless glass (the brand's); room cut
  beside and over the tires inside the skin (2.8 mm to the well before, 14.6 front and 23.7
  rear; the front still cannot steer under its lids) and the cabin tub out of the rear wells.
  356,940 triangles (293,582). For the pack the lit face sits right under the lens and the
  channels' walls are a 1 mm sheet (bare, they were baked down onto the lit face). Pack
  rebuilt, every check passing: 144,693, 59,996, 20,358, 5,057 triangles, standard class,
  texels 404 px/m (5th percentile), LOD3 12.7 of 40 degrees, 0.016 of 0.10 bent, 0.014 of
  0.04 texture. Not published.
- **Brakk Hauler** (`docs/progress/AG18/brakk_hauler/`, the Brakk pilot, now on
  `vehicles/brands/brakk.py`, its wheel bound to the car's sizes as its copy built it): the
  corner pylons housings of plates sunk 30 mm into the chamfers with two pockets 50 mm deep,
  an LED bar right under a clear (front) or red (rear) lens in a V of reflector plates and an
  amber cell on a reflector plate under an amber lens, bolted bezels, a guard of bars over
  the bar; the roof bar a frame over a pocket, eight cells of three LED modules in reflector
  cups behind one clear lens, amber end lamps in pockets of bolted end plates; work lamps
  and the stop lamp as housings with reflectors or LEDs under lenses; a fuel flap cut through
  each quarter; 3.5 mm shut lines (8 mm before; the plates keep their 8 mm bevel); thick
  glass frames in `"frame"` mode; the kit's wipers. Street distances: the front upper
  wishbones' ball joints lower and the tie rods nearer the axle (7.1 mm and no steering to
  47.8 mm and 20 degrees), the rear dampers inboard and the fender gussets shorter (13.5 mm
  to 33.1 mm), the cabin tub inside the hull (41% in the open to none). 259,196 triangles
  (230,460). Every check `ok` (tires, symmetry and through were `look`; the one-sided parts
  told as meant). The amber cells first stood as reflector bowls whose emitters baked white
  in the pack; they are lit faces under the lens now. Pack rebuilt, every check passing:
  139,138, 57,536, 20,230, 8,071 triangles, large class, texels 331 px/m (5th percentile),
  LOD3 18.4 of 40 degrees, 0.025 of 0.10 bent, 0.0058 of 0.04 texture. Not published.
- **Tanager Mino** (`docs/progress/AG18/tanager_mino/`, the Tanager pilot, now on
  `vehicles/brands/tanager.py`, its windows' cutter planes in a subclass): each visor a hole
  across the nose and the tail face (the paint's 14 mm rim its walls, a gloss black back
  plate 14 mm in) under a gloss black surround 9.5 mm proud and a clear lens, laid on the
  uncut skin (the skin cut out as a lens zigzagged at the face's rounded ends); in it a lamp
  at each end (chrome plate, a light guide ring in a frosted sleeve, red behind, three LED
  cups on a dark tray), the light bar a guide on a chrome strip, the display's lit dots on a
  screen under a smoked lens of its own, the lit faces 2 to 4 mm proud of the skin (LOD3
  draws the nose's flat face across the hole: deeper, in a first build's pocket, they were
  lost there under a dark lid; no small rings, which LOD3 fills); fog and reverse lamps LED
  cups in blocks of clear lens, the high stop lamp a lit bar in a block of red lens, amber
  side repeaters in holes under flush lenses; the charge door cut, door pulls in cups cut
  14 mm in, washer jets, 3.5 mm shut lines (2.4 before); frit borders on every pane inside
  the fat seals. The flat end faces' cut triangles shaded in stars: their faces in the
  plane are flat shaded and the folded slivers taken out. Street distances: the wells'
  inner walls 5 cm further in inside the skin and the cabin tub shaped round them (0.0 mm
  and no steering to 51.9 mm and 35 degrees); the tires stood 7 mm in the ground (the kit's
  road tread folds on a tire under 0.185 m; the brand's `NARROW` tread, the Cab and the
  Porter keep theirs until redone). A hood service flap was tried and left out (stars on the
  hood's curve). 276,187 triangles (223,689). Checks: tires `ok` (FAIL before), symmetry
  `look` (`body.screen` 3.8 mm off at a window corner; the one-sided parts told as meant),
  the rest `ok`. Pack rebuilt, every check passing: 143,087, 59,994, 20,076, 5,361
  triangles, standard class, texels 489 px/m (5th percentile), LOD3 15.4 of 40 degrees,
  0.024 of 0.10 bent, 0.033 of 0.04 texture; LOD3 keeps the lamps and bars lit. Not
  published.
- **Halcyon Sable** (`docs/progress/AG18/halcyon_sable/`, on `vehicles/brands/halcyon.py`):
  the Vanta-R's lamps on its own body: the nose strip a channel 36 by 40 mm in a 56 mm even
  band under a clear lens, a lit bar right under the lens and three hexagonal projectors; the
  tail halo one closed channel 46 mm wide round the whole tail under a red lens, a red lit bar
  over a chrome floor; the handles either side of the pillarless split and the hexagonal
  charge flaps cut; 3.5 mm shut lines; frit on the side, roof and rear panes, the windshield
  halves on a mirrored gloss frame; the kit's wipers. Street distances: a lower arch cut inside
  the skin for the front tires, the rear wells' inner walls, the cabin floor, bulkhead and rear
  seats in (4.8 mm and no steering to 34.2 mm and 30 degrees in front, 11.8 to 31.8 mm
  behind). 280,675 triangles (250,465). Checks: tires `ok` (was `look`), symmetry `look` (the
  lightband 4.2 mm at a corner of the halo; the driver's wheel told as meant), the rest `ok`.
  For the pack: a 30 mm halo left the band as two thin rings that wrecked LOD3 over the tail,
  1 mm sheets on the channels' walls became spikes in LOD3, and dense lamp sweeps and ten slot
  pockets starved it (the slots are strips again). Pack rebuilt, every check passing:
  148,918, 59,987, 20,187, 5,132 triangles, standard class, texels 346 px/m (5th
  percentile), LOD3 32.6 of 40 degrees, 0.077 of 0.10 bent, 0.0074 of 0.04 texture (main's
  LOD3 measured 20.7 degrees and 0.038 bent but reads no better in the sheet's LOD row: its
  glass shatters, the new one's flanks and fenders hold). Not published.
- **Halcyon Ridge** (`docs/progress/AG18/halcyon_ridge/`, on `vehicles/brands/halcyon.py`):
  the Sable's lamps on the crossover: the nose strip a channel 36 by 40 mm in a 56 mm even
  band under a clear lens, a lit bar right under the lens (the intakes' hexagonal pods stay
  the main beams); the tail ring one closed channel 42 mm wide under a red lens built apart
  on the skin's normals (cut from the band, the skin's lens broke into shards; the trace's
  normals at the bottom's middle had snapped onto a face inside and had to be turned out),
  a red lit bar over a chrome floor; the door handles and the hexagonal charge flap cut
  (the flap lower, off the crease into the spine's arm: an outline across it emptied the
  hull); 3.5 mm shut lines; frit on the side and hatch panes, the windshield on a mirrored
  gloss frame; the kit's wipers. Street distances: a lower arch cut inside the skin for the
  front tires and the rear wells' inner walls 25 mm in (14.5 mm and no steering to 45.7 mm
  and 25 degrees in front, 39.5 mm behind), the cabin floor between the rear wells shorter
  and higher (`through` ok). 250,007 triangles (223,779). Checks: tires `ok` (was `look`),
  through `ok` (was `look`), symmetry `look` (the lightband 12.5 mm at a lower corner of the
  ring; the driver's wheel and the keel's lettering told as meant), the rest `ok`. Pack
  rebuilt, every check passing: 147,737, 59,992, 20,364, 5,118 triangles, standard class,
  texels 375 px/m (5th percentile), LOD3 21.6 of 40 degrees, 0.041 of 0.10 bent, 0.010 of
  0.04 texture (main 24.5, 0.048, 0.007); its LOD row reads as main's, the tail ring baked
  lit. Not published.
- **Pilots' lessons**: a lens cut from a doubly curved skin with `"skin"` keeps the
  boolean's slivers (its reflections zigzag): build it as its own band or slab along the cut.
  In the pack, a lit face deep under a lens bakes as dashes, emitters deep in reflector
  bowls bake white, bare channel walls are baked down onto the lit face (give them a 1 mm
  solidify); a lamp's pocket cup collapses into a dark lid at LOD3, so a lamp that must read
  far off stands proud of the skin under its lens. Many thin cuts in one face tear apart in
  the far LODs. Lettering floating off a leaning face mirrors a ghost: lay it on the face.
- **Aurel set aside** (Swagnik, 2026-11-12: not in use for now): the Prelate's step B pass
  (its slot grille tore in the pack's far LODs) is kept on branch
  `claude/ag18-prelate-step-b-wip`, not merged; the Aurels are left out of the next batches.
- **Kestrel Meridian** (`docs/progress/AG18/kestrel_meridian/`, now on
  `vehicles/brands/kestrel.py`): the Dart's family on the sedan's hull. The mouth's three
  lamp cells each side in a slot cut 40 mm into its back wall, 3 mm proud of it between
  bright dividers, under a clear lens in a dark surround standing 12 mm proud (a lens flush
  with the wall went dark in the pack's LOD3, the wall drawn across the slot); the chine's
  knife edge cut into lit channels under clear and red lenses at the prow (0.80 m, the light
  blade over the mouth now leaving from it) and the stern (0.29 m); the stern bar a channel
  under a red lens with a red core and ribs; the keel blade's foot a lamp channel along
  3.30 m; vanes in the six thruster slots; the shoulder groove (traced every 4 cm), both door
  releases and the charge flap cut; 3.5 mm shut lines; frit on every pane; the maker's name
  laid on its band in letters 5 mm proud (flat, the pack baked them and lost strokes). Step
  A's cabin tub in the open (16.8 mm under the rear floor's corner) fixed locally: the
  floor's rear corners cut in, a step up under the rear bench, the dash and door cards
  narrower at their foot (`through` ok). The one-sided boarding step and the yoke told as
  meant. 119,902 triangles (90,334). Checks: through `ok` (was `look`), symmetry `look` (the
  pod, fin code and stern name, 3 to 11 mm, as before), the rest `ok`. Pack rebuilt, every
  check passing: 82,363, 49,417, 20,381, 5,109 triangles, standard class, texels 374 px/m
  (5th percentile), LOD3 25.3 of 40 degrees, 0.051 of 0.10 bent, 0.033 of 0.04 texture (main
  31.0, 0.065, 0.0397). Its far LOD starved at first and dropped the prow's stem: the
  shoulder groove and the chine channels traced less densely and the stem's foot 38 mm
  lower, its LOD row reads as main's. Not published.
- **Kestrel Atlas** (`docs/progress/AG18/kestrel_atlas/`, now on `vehicles/brands/kestrel.py`
  with the heavy pods): the family's lamps on the hauler. The prow's four work lamp cells each
  side in a slot cut 40 mm into the mouth's back wall, 3 mm proud of it between bright
  dividers, under a clear lens in a dark surround 12 mm proud; the chine's knife edge cut into
  lit channels under clear and red lenses at the prow (0.78 m) and the stern (0.30 m); the
  stern band made even (35 mm all round; under the bed's edge it had narrowed to about 10 mm)
  and the stern bar two channels in it under a red lens (an unbroken path over the rail ends'
  step folded and emptied the hull); the hoist beam's high tail light two lamps of three red
  cells under a red lens standing proud of the beam, the maker's name laid on the beam in
  letters 5 mm proud; the keel blade's foot a lamp channel along 3.70 m; the roof's work lamps
  cells behind a clear lens in a rim; vanes in the six thruster slots; the line under the
  shoulder, the door release and the charge flap cut; 3.5 mm shut lines; frit on every pane.
  Step A's cabin tub in the open (35%, up to 125 mm, under the prow) fixed locally: the dash
  follows the hull's flare and stops 100 mm further back, the floor's front corners cut in,
  the back wall and the door cards follow the flanks (`through` ok). The load, the roof's
  beacon and gear and the yoke told as meant. 181,915 triangles (151,203). Checks: through
  `ok` (was `look`), symmetry `look` (the pods, drum stencil and fin code as before, the even
  band 9.0 mm and the name 5.2 mm), the rest `ok`. Pack rebuilt, every check passing:
  118,747, 59,998, 20,293, 8,210 triangles, large class, texels 322 px/m (5th percentile),
  LOD3 37.3 of 40 degrees, 0.091 of 0.10 bent, 0.026 of 0.04 texture (main 37.3, 0.080,
  0.030); its LOD row reads as main's, the prow's cells lit at LOD3, the charge flap a dark
  dot there. Not published.
- **Orrin Pebble** (`docs/progress/AG18/orrin_pebble/`, on `vehicles/brands/orrin.py`, which
  gains `lune_cut` and `NARROW` and a `tread` for `disc`): the waist ribbon channels cut
  along the widest line, 17 mm wide and 9 mm deep, round the nose, round the tail and along
  each petal to its flank flap, each stopping 80 mm short of a shut line (one channel all
  round split the nose and tail panels in two, which LOD3 collapsed apart), a lit face right
  under a flush lens of its own, wider than the channel's mouth, its edges tucked under the
  paint (clear in front, red behind, unbroken: cells came apart into dashes far off), the pole
  pebbles kept; an oval flap cut round each flank pebble (the left the charge port's) in
  place of the hairline ring; the crescent slots and the leaf's grab recess told to the
  checks (ten cutter holes before, none now); the kit's 2.4 mm shut lines kept (at 3.5 mm,
  and with the channels 30 mm from the petal cuts, LOD2 and LOD3 tore dark round the cuts
  and the glass edge over the petal); the dome keeps its
  frameless glass. Step A's tires: room cut inside the skin beside the sidewalls under the
  eyelids (0.0 mm to the well before, 16.2 front and 16.1 rear) and a narrow road tread (the
  kit's stood 7 mm into the ground; 0.0 now); the front still cannot steer under its lids.
  324,498 triangles (266,030). For the pack the channels' walls are a 1 mm sheet (bare,
  the lit face baked dark) cut into 4.5 cm pieces across the channel (`chop`): whole, 1.8 m
  of thin sheet round the nose starved LOD3 (ratio 0.025) and collapsed into dark shards over
  the paint, 9 cm pieces left dark specks at LOD2; under 5 cm, LOD2 and LOD3 leave them out
  (ratio 0.07), and the wide lit face keeps the line lit where the mouth's edges move (as
  wide as the lens, the mouth showed as a dark slit beside it). Pack rebuilt, every check
  passing: 148,060, 59,993, 19,949, 5,067 triangles, standard class, texels 569 px/m (5th
  percentile), LOD3 5.9 of 40 degrees, 0.007 of 0.10 bent, 0.008 of 0.04 texture (main 6.2,
  0.006, 0.009); the ribbon one lit line at every LOD, LOD2 and LOD3 reading as main's. Not published.
- **Orrin Aria** (`docs/progress/AG18/orrin_aria/`, on `vehicles/brands/orrin.py`, which
  gains the Pebble's channel parts as copies, `channel_lamp` among them, and a `chop` that
  splits only the faces near each cut; the Lumen and the Pebble build as before): the light
  ribbons channels cut into each body piece, 16 mm wide and 9 mm deep (round the nose, along
  each fender pod from behind the wheel round its tip and up the slot, down each buttress and
  on along the hip's crest round its tip to the tail blade's light bar, the buttress's
  channel running into the hip's from under the leg), each with the Pebble's flush lens (set
  1.2 mm under the skin: on the nose's tight curve a flush lens's edges stood proud), wide
  lit face and chopped 1 mm walls; side markers as short channels; a round flap cut round
  each charge port with its light ring inside; the door pulls a crescent recess; the
  crescents and the wheel openings told to the checks (twelve cutter holes, none now; four
  were the wells breaking through the skin over the tires, their arches now lowered at the
  top); the kit's 2.4 mm shut lines kept; the frameless teardrop canopy unchanged. Step A's
  tires: room cut beside the front tires in the core and the pods' wells (each cutter a solid
  of its own: two overlapping in one emptied a pod), 0.0 front and 2.8 mm rear before, 5.0
  now; the front still cannot steer. 393,388 triangles (501,460): pods and hips at
  subdivision 3, the yoke and the liner at 2, the channels and lamps sampled coarser, the
  tread at 80 segments. Pack rebuilt, every check passing: 145,467, 59,963, 20,262, 5,141
  triangles, standard class, texels 393 px/m (5th percentile), LOD3 15.8 of 40 degrees,
  0.023 of 0.10 bent, 0.010 of 0.04 texture (main 15.0, 0.022, 0.010); its LOD row reads as
  main's. Not published.
- **Brakk Bastion** (`docs/progress/AG18/brakk_bastion/`, on `vehicles/brands/brakk.py`, its
  wheel bound to the car's sizes with the hub motor; the module gains `lamp_pylon`, the
  Hauler's step B pylon, which the Hauler keeps as its own copy and builds as before, signed
  the same): the corner pylons as the Hauler's (housings sunk into the chamfers, an LED bar
  under a clear or red lens in a reflector V, an amber cell under an amber lens, bolted
  bezels, a guard); the prow blade a framed LED bar under a clear lens, proud of the nose;
  the roof bar eight cells of three LED modules behind one lens with amber end lamps in
  bolted end plates; new work lamps on the rack's rear bar; the stop lamp eight LEDs under a
  red lens; the charge port's flap an octagon cut through each nose side (a raised plate on
  the left only before); 3.5 mm shut lines; `"frame"` glass; the kit's wipers. Step A: the
  cabin tub's floor and the rear seat backs inside the hull (none in the open now), the
  one-sided parts told as meant; every check `ok` (symmetry and through were `look`).
  297,973 triangles (269,389). Pack rebuilt, every check passing: 145,150, 59,993, 20,233,
  8,187 triangles, large class, texels 330 px/m (5th percentile), LOD3 12.7 of 40 degrees,
  0.016 of 0.10 bent, 0.005 of 0.04 texture (main 16.9, 0.021, 0.006); its LOD row reads as
  main's, the lamps lit at every LOD.
- **Brakk Mule** (`docs/progress/AG18/brakk_mule/`, on `vehicles/brands/brakk.py`, its wheel
  bound to the car's sizes with the hub motor, signed the same as main before any change;
  `lamp_pylon` gains `bar`, the LED bar's width, 18 mm by default, the Hauler and the Bastion
  signed the same before and after): the brand's step B pylons on every chamfered corner
  (white with a guard on the cab's face, tall red on the box's tail posts, tall amber markers
  on the box's front posts), each bar the window's width (the 18 mm bar left the V's chrome
  to the bake, which drew the amber markers dark at every LOD); the face blade a framed LED
  bar under a clear lens; the roof bar as the Bastion's (the same housing): eight cells of
  three LED modules behind one lens, amber end lamps in bolted end plates; the stop lamp ten
  LEDs under a red lens; reversing lamps and fender markers LED bars under lenses in bezels;
  a recess cut behind each door handle; 3.5 mm shut lines; `"frame"` glass; the kit's wipers.
  A charge flap cut through each nose side, as the Bastion's, was left out: its plate
  collapsed at LOD2 and LOD3 into a black octagon. Step A: the fender plates' folded edge
  60 mm deep (80), tires 35.3 mm clear (22.2), the dash inside the hull and symmetric, the
  one-sided parts (the roller door and all it shows, ladder, under-run bars, plates, whips,
  wipers, ...) told as meant; the cab roof hatch's lean fixed. Every check `ok` (tires,
  symmetry and through were `look`). 392,506 triangles (364,552). Pack rebuilt, every check
  passing: 146,484, 59,991, 20,080, 8,187 triangles, large class, texels 244 px/m (5th
  percentile), LOD3 14.3 of 40 degrees, 0.019 of 0.10 bent, 0.007 of 0.04 texture (main
  13.4, 0.015, 0.007); the lamps lit at every LOD. Published with the Bastion as
  `vehicle-packs-2026-11-13d`.
- **Next**: the other cars of the Brakk and Tanager brands on the
  pilots' patterns (Cab, Porter), each switching to its `vehicles/brands/` module, with step A's street-distance
  findings fixed as it is redone.

### Parked in Delta Megacity on the PC (2026-11-12)

Results: [`docs/progress/AG18/delta_at3/`](progress/AG18/delta_at3/README.md).

- **The packs** fetched from the release (12, then 12b) on the PC, none built; `carkit.setup_render`
  now takes OptiX, CUDA, HIP or oneAPI where Blender has no Metal (on Windows the renders and
  bakes had fallen back to the CPU).
- **Delta Megacity** with AT3's plan: 3,431 parked cars as 18 models in 57 placements (456.0 M
  triangles at LOD0, 18.6 M at LOD3), imported over the AT3 import; the city check passes with
  them; the vehicle check's meshes, placements and wheels pass, the Kestrel Atlas's collision
  fails (side traces hit 76 of 114: its hulls leave the open cab uncovered at middle height, the
  same in 12 and 12b).

### Game packs with cabins (2026-11-25 to 2026-11-27)

- **`vehicles/game.py`**: a car's cabin (`interior.*`) packed with budgets of its own (LOD0
  150,000 exterior and 50,000 cabin, LOD1 60,000 and 10,000; dropped from LOD2), piloted on
  the Vanta-R and Mino; then (1f813f4c) a far LOD more than 10% over budget made again at a
  target scaled by its overshoot, the large class from 50 m2 of exterior (55: a cabin hides
  faces once counted as exterior; the Bastion fell to 54.9 m2), a cabin's texel weight 0.7
  brought down to 0.4 at most where the exterior's 5th percentile falls under its floor.
- **Rebuilt on Windows** (Blender 5.2, one car at a time): the 15 cars in the cities, and
  first packs of the Halcyon Kite, Tanager Linnet, Orrin Tide and Brakk Burro, every check
  passing; LOD0 105,255 (Dart) to 195,138 (Bastion) triangles, LOD1 52,638 to 69,995, 25 to
  220 minutes a car. Proofs and reports in each car's folder. Released as
  `vehicle-packs-2026-11-27` (19 packs, 546 MB, `packs.json`); the four new cars joined the
  parked table on 2026-11-28 (below).
- **Seen in the proofs**: LOD3 fronts torn or folded (Lumen's hood folded, with a dark
  hood patch at LOD1; the Cab's nose and a bright patch on its door window; the Porter's
  A-pillar; the Meridian's hood; the Kite's pale windshield; the Linnet's door; the Burro's
  grille a dark block; the Pebble's small side tear); the Linnet's front bumper baked in body
  color at every LOD.
- **Fixed** (9722afa6): LOD3's body made from LOD2's (`LOD_FROM_PREV` 3), its UVs, normals
  and fidelity still from LOD0: collapsed from LOD0 straight to a few percent, the panels
  crumpled and tore at the nose and arches. A kept piece under baked-down detail is a bake
  source, so the rays no longer pass through it to the surface behind (the Linnet's bumper
  took the nose's paint). Rebuilt with both and republished into the release: the Lumen,
  Linnet, Cab, Porter, Meridian, Kite, Burro and Tide (LOD3 4,927 to 8,202 triangles, 56 to
  233 minutes a car), each LOD3 whole at the front, faceted. The Pebble's rebuild was not
  published: from LOD2 its LOD3 carried LOD2's tear along the rear window and folded at the
  front quarter, so its released LOD3, from LOD0, stays.
- **Parked** (2026-11-28, `assetgen/parked/table.py`): the four new cars join the district
  table, each in its brand's group: the Kite upscale and sport (most in the entertainment
  market and midtown), the Tide upscale and private (the residential heights, the research
  campus, the corporate core), the Linnet everyday and private (Tanager's common car: the old
  town, the megablocks, midtown), the Burro work (the port, the old town, the megablocks,
  the spaceport). lifegen's `FLEET_KINDS` lists them (the Burro a pickup). Delta's 3,568
  parked cars on the live build: 3,558 placed as 19 models (15 before), the Linnet 387, the
  Tide 293, the Kite 137, the Burro 38; every vehicle check passes, one curb neighbor of one
  model in 3,001 as before. In Unreal, at Delta's next import: 652 million triangles at LOD0
  (507 before: the new packs carry their cabins), 19.5 million at LOD3 (19.9).
- **Hulls and faces without area** (2026-11-29, `vehicles/game.py`): Delta's vehicle check
  failed the Kestrel Atlas (side traces at mid height fell through at x 0.05 m, a crack
  between two slab hulls) and the Brakk Hauler (Unreal dropped 64 of its glass's 1,004
  triangles, 6.4% against the check's 2%). Each hull now takes the surface's own cut by its
  slab's end planes, and a split slab's lower and upper hull each take the cut at the
  beltline, so the hulls meet all round; `drop_degenerate` deletes the faces without area
  (or with an edge under 1 micrometer) before export. A first try collapsed their short
  edges instead, which merged corners across UV seams and stretched slivers over the atlas
  (the Atlas's UV overlap 0.0228, over the 0.005 limit); deleting moves no other face's UVs.
  Both packs rebuilt, every check passing, and released again in `vehicle-packs-2026-11-27`;
  Delta's next check then found the Vanta-R's glass the same (64 of 3,100 dropped), rebuilt too.

## Order

```
 AG0 ─┬─> AG1 ─> AG2 ─> AG3 ─> AG4 ─> AG5 ──┐
      │     └──> AG6 ───────────────────────┤
      ├─> AG7 ──────────────────────────────┼─> AG9 ─> AG10 (after M14), AG11
      └─> AG8 ──────────────────────────────┘
```

The building line (AG1 to AG5) is one session at a time; AG6, AG7 and AG8 can run beside it
as separate local sessions. AG0's briefs only read citygen; its Unreal part waits for M15
and the exporter's move to its own package. Section 14.12 of the scope has the rules.

## Unreal

Every milestone updates the shared Unreal exporter for what it adds (scope section 14, the
**Unreal** line of each; [`unreal_export.md`](unreal_export.md)). A milestone session does not
have to run Unreal: when it is done, the coordinating session decides whether an Unreal check
is needed and runs it in a separate session; its results go in `docs/progress/AG<n>/unreal/`
and its entry here notes it.

## Progress output

`assetgen build`, `preview`, `materials preview|board`, `library`, `streets`, `water`, `props`
and `ground` say
what they are doing on stderr (`assetgen/progress.py`, the interface of stage 1's
`citygen/progress.py`, which it will import once that lands): a line per stage (load, briefs,
genomes, shells and parts, the library on first use, building checks, streets, signage,
props, materials), a bar with n of N and the time left where the count is known (tiles as the
workers return them, buildings, library sets and atlases, the packs the density check reads,
Blender's views, sheet cells and boards), the time of each stage at the end. The streets and
props stages (seconds) and the library's own loop are wrapped from their callers, since
their code is in the code hashes their manifests and contributions record (`assetgen
library` drives its bar from the library's log lines, `materials/build.generate`). On a terminal
the bar is one line redrawn in place; piped, plain lines at 0, 25, 50, 75 and 100 % or every
30 s. Worker processes never print; the Blender scripts print `CGPROGRESS start|done <name>`
per view, which `assetgen/blenderrun.py` reads as Blender runs. `--quiet` (or
`CYBERGEN_QUIET=1`) turns it off. Stdout keeps the reports; no output file changes.

## Outputs

Each milestone's builds, previews and report go in `docs/progress/AG<n>/`; while a session
runs, it pushes snapshot images to its branch under `docs/progress/AG<n>/wip/`. Generated
assets are not in git.

## Commands

```
.venv/bin/python -m assetgen spec validate SPEC [--build BUILD]          # asset spec (AG0)
.venv/bin/python -m assetgen brief BUILD [--spec SPEC]                  # briefs and hashes (AG0)
.venv/bin/python -m assetgen brief diff A B                             # what changed (AG0)
.venv/bin/python -m assetgen spike OUT --quantized                      # the spike buildings (AG0)
.venv/bin/python -m assetgen build BUILD [--spec asset_spec.json]       # assets (AG1 on)
.venv/bin/python -m assetgen streets BUILD [--spec SPEC] [--workers 4]   # street packs (AG7)
.venv/bin/python -m assetgen library [OUT] [--density 512]              # texture library (AG6)
.venv/bin/python -m assetgen materials preview BUILD [--night]          # textured renders (AG6)
.venv/bin/python -m assetgen materials board OUT                        # material boards (AG6)
.venv/bin/python -m assetgen streets seam BASE REGEN --district NAME    # what a regeneration changed (AG7)
.venv/bin/python -m assetgen water BUILD [--workers 4]                  # water (AG12)
.venv/bin/python -m assetgen ground BUILD [--workers 4]                 # ground cover and grass (AG13)
.venv/bin/python -m assetgen review BUILD --prev P                      # art-direction round (AG5)
.venv/bin/python -m citygen unreal BUILD PROJECT                        # the city with its assets in Unreal
.venv/bin/python -m assetgen sweep --suite m8a --out DIR                # (AG9)
.venv/bin/python -m assetgen lock BUILD --release 1.0                   # (AG9)
```
