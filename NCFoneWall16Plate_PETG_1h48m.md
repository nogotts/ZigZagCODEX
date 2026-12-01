# NCF oneWall16Plate — bed-off continuation

Print after the existing 8wall and NC0.36 TopRing jobs, retaining the same plate, coordinates and bed compensation. Do not power-cycle, home, or manually move the axes between these files.

- File: `NCFoneWall16Plate_PETG_1h48m.gcode`.
- All three circular centres are already X128.000, Y126.000 mm. No XY translation, scaling or rotation is applied.
- Base plane is Z0.430 mm, as requested. The source has a 0.070 mm first layer, so first deposition is Z0.500 mm, not Z0.430 mm. All 191 layers and 145,772 deposition moves are retained; last deposition is Z11.930 mm.
- Bed heater is off throughout: M140 S0, no M190 and no cooling wait.
- Heating/loading preparation is identical to the prior bed-off NC0.36 file: nozzle 245 C, AMS slot 0, brief 5 mm filament prime at the rear waste chute. No homing, calibration, probing or build-plate purge line.
- Model XY, E, extrusion feeds, widths, pressure advance, cooling and acceleration match the upload. Model/hop/shutdown Z values are shifted +0.430 mm.
- Early non-extruding XY travels lift vertically to at least Z1.800 before moving sideways (40 mm/s maximum for these raised travels), then return vertically to the source's shifted travel height. Feed is restored before the next source move. Low full-circle helical hops are replaced with vertical lifts; higher native hops remain. Native source extrusion-end wipes and retractions are preserved.
- Original source shutdown/unloading is retained, with Z parks shifted by the same offset. Previous files remain unchanged.

## Support and clearance

The existing NC0.36 ring finishes at Z0.790 mm. Its innermost first-layer centreline radius is about 27.398 mm, while the new part's outermost centreline radius is about 26.900 mm. The new geometry fits inside the opening without overlapping the ring's deposited centreline paths. The drawing shows exact deposited XY segments, with a height-envelope illustration at the edge.

The existing 8wall and NC0.36 files contain rings only: they provide no substrate beneath this new interior part. At the requested base plane, its first-layer underside is Z0.430 mm above the build plate. Without separately supplied material/support there, this first layer is unsupported. The file keeps the requested height; raised travel does not solve this support gap.

The raised travel check establishes programmed centreline clearance over the ring. It does not establish the physical clearance of the nozzle cone/shroud during extrusion in the tight radial gap; that depends on the installed hardware and the actual printed beads.

## Verification

The validation JSON records a move-by-move independent comparison of all 145,772 deposited segments and all 191 layers. All non-extruding XY travels and retained helical hops were checked for at least Z1.800 clearance. Heating/loading matches the prior NC0.36 preparation, and no bed wait, homing, calibration or XYZ origin reset is present.
