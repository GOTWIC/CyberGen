# AG18: hero vehicles

Twenty-five vehicles designed by hand, one Blender script each (`vehicles/cars/`), on a shared
kit (`vehicles/carkit.py`). Seven made-up brands, three models each and a fourth for Halcyon, Orrin, Brakk and Tanager
(2026-11-24); a brand is a design
language in geometry and texture, never in color (`vehicles/BRANDS.md`). Scope and the plan
for what comes next: `docs/assetgen_scope.md`, 14.19. Each folder holds one 4K multi-view
sheet and the car's notes, and, for the 22 cars with a game pack, its proof (`game.jpg`) and
report (`game_report.json`); the pack itself is built by `vehicles/game.py` outside git
(format: `vehicles/GAME.md`).

![line-up](lineup.jpg)

The whole roster at one scale (`vehicles/blender.sh vehicles/lineup.py`).

| Brand | Model | Type | Seats | Length | Sheet | Game pack |
|---|---|---|---|---|---|---|
| Halcyon | Vanta-R | mid-engined supercar | 2 | 4.69 m | [vanta_r](vanta_r/sheet.jpg) | [proof](vanta_r/game.jpg) |
| Halcyon | Sable | four-door fastback grand tourer | 4 | 5.11 m | [halcyon_sable](halcyon_sable/sheet.jpg) | [proof](halcyon_sable/game.jpg) |
| Halcyon | Ridge | performance crossover | 4 | 4.75 m | [halcyon_ridge](halcyon_ridge/sheet.jpg) | [proof](halcyon_ridge/game.jpg) |
| Halcyon | Kite | hot hatch, three doors | 2 + 2 | 4.05 m | [halcyon_kite](halcyon_kite/sheet.jpg) | [proof](halcyon_kite/game.jpg) |
| Kestrel Aerodyne | Dart | hover coupe | 2 | 4.66 m | [kestrel_dart](kestrel_dart/sheet.jpg) | [proof](kestrel_dart/game.jpg) |
| Kestrel Aerodyne | Meridian | hover sedan | 4 | 5.32 m | [kestrel_meridian](kestrel_meridian/sheet.jpg) | [proof](kestrel_meridian/game.jpg) |
| Kestrel Aerodyne | Atlas | hover hauler with a load bed | 2 | 5.91 m | [kestrel_atlas](kestrel_atlas/sheet.jpg) | [proof](kestrel_atlas/game.jpg) |
| Orrin | Lumen | sedan under one leaf of glass | 4 | 5.03 m | [orrin_lumen](orrin_lumen/sheet.jpg) | [proof](orrin_lumen/game.jpg) |
| Orrin | Pebble | city pod, the dome lifts as the door | 2 | 2.82 m | [orrin_pebble](orrin_pebble/sheet.jpg) | [proof](orrin_pebble/game.jpg) |
| Orrin | Aria | hypercar with channels through the body | 2 | 4.74 m | [orrin_aria](orrin_aria/sheet.jpg) | [proof](orrin_aria/game.jpg) |
| Orrin | Tide | crossover estate under one canopy | 5 | 4.80 m | [orrin_tide](orrin_tide/sheet.jpg) | [proof](orrin_tide/game.jpg) |
| Brakk Industrial | Hauler | crew cab pickup, exposed wheels | 4 | 5.69 m | [brakk_hauler](brakk_hauler/sheet.jpg) | [proof](brakk_hauler/game.jpg) |
| Brakk Industrial | Bastion | armored utility vehicle | 4 | 5.11 m | [brakk_bastion](brakk_bastion/sheet.jpg) | [proof](brakk_bastion/game.jpg) |
| Brakk Industrial | Mule | six-wheel cargo van | 2 | 6.65 m | [brakk_mule](brakk_mule/sheet.jpg) | [proof](brakk_mule/game.jpg) |
| Brakk Industrial | Burro | compact two-door 4x4 | 2 | 4.02 m | [brakk_burro](brakk_burro/sheet.jpg) | [proof](brakk_burro/game.jpg) |
| Aurel | Prelate | formal coupe | 2 + 2 | 5.19 m | [aurel_prelate](aurel_prelate/sheet.jpg) | out of the cities until redesigned ([proof](aurel_prelate/game.jpg)) |
| Aurel | Regent | limousine | 4 | 5.92 m | [aurel_regent](aurel_regent/sheet.jpg) | out of the cities until redesigned ([proof](aurel_regent/game.jpg)) |
| Aurel | Zenith | hover grand tourer on a skirt of light | 4 | 5.42 m | [aurel_zenith](aurel_zenith/sheet.jpg) | out of the cities until redesigned ([proof](aurel_zenith/game.jpg)) |
| Vex | Wraith | open-wheel speedster of four pods | 2 | 4.37 m | [vex_wraith](vex_wraith/sheet.jpg) | to be redesigned, no pack |
| Vex | Halo | roadster on four hubless ring wheels | 2 | 4.31 m | [vex_halo](vex_halo/sheet.jpg) | to be redesigned, no pack |
| Vex | Strix | tandem track hypercar, floating fenders | 2 | 4.97 m | [vex_strix](vex_strix/sheet.jpg) | to be redesigned, no pack |
| Tanager | Mino | city car | 4 | 3.43 m | [tanager_mino](tanager_mino/sheet.jpg) | [proof](tanager_mino/game.jpg) |
| Tanager | Cab | driverless taxi with a sliding door | 4 | 4.55 m | [tanager_cab](tanager_cab/sheet.jpg) | [proof](tanager_cab/game.jpg) |
| Tanager | Porter | parcel-locker delivery van | 2 | 5.30 m | [tanager_porter](tanager_porter/sheet.jpg) | [proof](tanager_porter/game.jpg) |
| Tanager | Linnet | compact five-door | 5 | 4.18 m | [tanager_linnet](tanager_linnet/sheet.jpg) | [proof](tanager_linnet/game.jpg) |

## Trains

Two transit vehicles on the same kit, in `vehicles/trains/` (apart from the cars, so the
line-up, the survey and the parked cars' table never list them), each with a complete
interior to walk in: floor, lining, seats, poles, doors with their inner faces, displays,
lights. Sizes, floor heights and door places are the ones the transit runtime already runs
(`lifegen/presets.py`, `TRANSIT_MODES`). The line's color is one material (`paint2`); door
leaves, interior parts and running gear are objects of their own (`door.*`, `interior.*`,
`cab.*`, `bogie.*`, `mag.*`, `track.*`); `CYBERGEN_VARIANT=mid` builds the middle car of a
train and `CYBERGEN_SHUT=1` shuts the doors. No game packs yet and nothing in Unreal: the
trains there are still the stand-ins.

| Maker | Model | For | Size | Seats | Sheet | Interior |
|---|---|---|---|---|---|---|
| Caldera Transit Works | Strand | elevated rail and metro | 20.0 x 3.0 m, floor 1.15 m over the rail, three 1.4 m doors a side | 41 (49 in the middle car) | [caldera_strand](caldera_strand/sheet.jpg) | [inside](caldera_strand/interior.jpg) |
| Caldera Transit Works | Quill | sky tube pod | 9.0 x 2.4 x 2.7 m, one 1.4 m door a side, 209 mm clear of the 7 m tube | 16 (17 in the middle pod) | [caldera_quill](caldera_quill/sheet.jpg) | [inside](caldera_quill/interior.jpg) |

**Packs with cabins** (2026-11-25 to 27): every pack of a car in the cities rebuilt with its
cabin, and the Kite, Linnet, Tide and Burro packed for the first time, every check passing
(`vehicles/game.py`: a cabin's own triangle budget at LOD0 and LOD1, far LODs made again when
over budget), released as `vehicle-packs-2026-11-27`; the Aurels' proofs are from
2026-11-12. The far LOD's torn and folded fronts are fixed by making LOD3 from LOD2 (the
Lumen, Linnet, Cab, Porter, Meridian, Kite, Burro and Tide rebuilt; the Pebble keeps its
LOD3 from LOD0, which came out cleaner), and the Linnet's front bumper keeps its own color.
Since 2026-11-28 the four new cars park in the cities too (19 models in Delta's 3,558 parked
cars). The Atlas's collision hulls now meet all round and the Hauler's glass keeps no
faces without area, which Unreal dropped, nor does the Vanta-R's (2026-11-29, the three packs
rebuilt).

**In the cities** (step H): `assetgen vehicles BUILD` (also part of `assetgen build`) parks
the packs in a generated city in place of AG8's parked car variants: a model by its
district's archetype, wealth and danger, painted per placement, wherever its footprint fits
its parking lane (`assetgen/parked/`). Vesper Bay, its 912 parked cars as 17 models, in
Blender and Unreal: [`city/`](city/README.md).

**Lamps, cut lines and glass** (step B, in progress): lamps in channels and housings under
lenses, shut lines, handles and flaps cut through the skin, black frit borders on the glass;
the Vanta-R first ([`vanta_r`](vanta_r/README.md)), then the [Dart](kestrel_dart/README.md), [Lumen](orrin_lumen/README.md), [Hauler](brakk_hauler/README.md) and [Mino](tanager_mino/README.md), the [Sable](halcyon_sable/README.md), [Ridge](halcyon_ridge/README.md), [Meridian](kestrel_meridian/README.md), [Atlas](kestrel_atlas/README.md), [Pebble](orrin_pebble/README.md) and [Aria](orrin_aria/README.md), [Bastion](brakk_bastion/README.md) and [Mule](brakk_mule/README.md); the Tanager Cab and Porter next (the Aurels are set aside for now).

**What the kit's checks find** (step A): [`checks.md`](checks.md), a table of every car's
tire and ground clearances, symmetry, panel edges, cabin parts in the open and triangles,
and each car's `clay.jpg` and `zebra.jpg` beside its sheet (`python vehicles/survey.py
--docs`).

Each car's own README lists its size, its design, its brand's cues, what its designer would
improve and what the kit lacked for it. The packs' numbers per car (triangles per LOD, size
class, pack size, checks): `docs/assetgen_milestones.md`, AG18, phase 3.
