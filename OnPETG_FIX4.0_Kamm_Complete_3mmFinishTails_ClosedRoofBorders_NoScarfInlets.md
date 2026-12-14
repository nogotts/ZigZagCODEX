# OnPETG FIX4.0 — aligned continuation

This is a new copy of the latest complete Kamm assembly, `FIX4.0_Kamm_Complete_3mmFinishTails_ClosedRoofBorders_NoScarfInlets.gcode`. The original remains unchanged.

## Reference and alignment

Use `F70CF8wall0.4356ring_PETG_20m9s.gcode` as the build-plate ring reference. It is the newest build-plate ring variant in this repository; its bed setpoint is 70 C and its final deposition Z is 0.430 mm. The older uploaded `F56Ring1_PETG_39m15s.gcode` shares the same X128, Y126 centre, but finishes at Z1.020 mm.

The bounding rectangle of all main Kamm deposited geometry, including the lead-in roads but excluding the remote conditioning stack, originally has centre X128, Y128. All main and auxiliary print XY coordinates are translated by X0, Y-2 mm. No scaling, rotation, geometry changes, path reversal or reordering are applied.

The new main footprint is X113.616990 to X142.383010, Y112.710299 to Y139.289701 mm. Its centre is exactly X128, Y126. Shutdown waste-chute XY coordinates remain unchanged.

## Heights and conditioning

The main base plane is Z0.430 mm above the existing machine zero. The first layer retains its 0.060 mm thickness, so first main deposition is Z0.490 mm. All 141 main layers remain, finishing at Z8.890 mm. Original scarf Z ramps, main print travels and shutdown Z parks receive the same +0.430 mm shift. There is no G92 XYZ origin reset.

The ten existing remote 40 mm conditioning passes remain at build-plate heights Z0.060, 0.120, 0.180, 0.240, 0.300, 0.360, 0.420, 0.480, 0.540 and 0.600 mm. Their translated line is X90 to X130, Y93, wholly outside the ring. Their existing travel sequencing and speeds remain. These passes occur after main layer 10 and before main layer 11, as in FIX4.0.

## Preparation and bed

The user requested heating/loading only and no bed heating. This copy removes FIX4.0's homing, probing, calibration, build-plate load line and startup Z-trim reset. It reuses the earlier bed-off NC preparation: heat/load AMS slot 0 at the rear chute and perform a brief 5 mm filament prime there. Initial nozzle target is 255 C, matching FIX4.0; the original after-layer-10 transition to 245 C is retained. The original material-loading feed setting and source motion-limit configuration are retained.

M140 S0 disables the bed heater at the beginning and throughout all print stages. There is no M190 or bed-cooling wait. Residual heat from F70CF8wall may remain.

Keep the same plate and valid printer coordinates/bed compensation. Do not power-cycle, home or move axes manually between the base job and this continuation. The intended PETG print surface must actually be at Z0.430 beneath the device. A ring alone does not form a solid substrate inside its opening.

## Preserved and verified

All 18,264 main and ten auxiliary deposition moves were independently compared to FIX4.0. E values, extrusion feeds, annotated widths, acceleration, nozzle targets, K values, fan commands, arc I/J offsets, scarves, native wipes and print order are unchanged. Bed targets change to zero. No extra in-print travel waypoints, repeated dips, wipes, priming roads or tuning moves were introduced.

All 29,579 copied source commands were checked, permitting only the stated XY/Z transformations and bed-off command. The source file remains unchanged. See the adjacent validation JSON and alignment SVG/PNG.
