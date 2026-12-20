# Unstripped originals

The files here are the maps as they were before `tools/map_planes/strip_planes.py`
(in proxeeus/eqemu-docker) removed the zone-wide flat floor and sky lid from their main
mesh, and disabled the navmesh polys that lay on those sheets. The zone server never reads
this folder: it loads `base/<zone>.map` and `nav/<zone>.nav` only.

| Zone | Removed from the map | Nav |
|---|---|---|
| nektulos | floor z -199.0 (542 tris), lid z 512.9 (464 tris) | unchanged (no polys on them) |
| commons | floor z -290.0 (531 tris), lid z 500.0 (537 tris) | unchanged (no polys on them) |
| lavastorm | floor z -378.0 (152 tris), lid z 614.9 (143 tris) | 1325 polys on the floor flagged PathingDisabled |

To roll a zone back, copy its files from here over the ones in `base/`, `nav/` and
`legacy/`, then restart that zone (`#zoneshutdown <zone>`; eqlaunch starts it again).
