# NCTopRing — aligned second print

1. Print `F8wall0.4356ring_PETG_20m9s.gcode` first. It retains the complete uploaded8wall setup, calibration, print and shutdown. Only the four starting nozzle-load-line deposition feeds change to20mm/s. An explicit original corner-travel feed keeps that move and its following stationary prime at their original speeds. Coordinates,E values, model commands and formatting are otherwise unchanged.
2. Keep the plate and base in place. Do not power-cycle, disable/move axes manually, or otherwise lose the printer's position reference.
3. Run `NCTopRing.gcode` as the separate second file. It reheats to245°C nozzle /85°C bed and reloads the same AMS slot0 used by the uploads. A brief5mm filament prime occurs only at the rear waste chute, followed by the source's short garbage-wipe movement. There is no build-plate purge line.

NCTopRing contains no homing, bed probing/levelling, vibration calibration, flow calibration, original machine-start sequence or coordinate-origin reset. It restores only the required print modes, motor currents, extrusion multiplier, K0.05 and source fans/acceleration. Valid machine coordinates and the retained bed compensation are prerequisites; this file cannot recover alignment after position reference or plate placement is lost.

## Alignment and height

Both uploaded rings already share centreX128.000,Y126.000mm, determined from the symmetric first-layer deposition bounds. No XY shift, scaling or rotation is applied.8wall's maximum deposition Z is0.430mm, despite the filename containing0.4356.

Every absolute TopRing model/interlayer-hop/footer Z is shifted+0.430mm. No G92Z0 command is used. Thus the TopRing virtual base plane is the existing8wall surface, while the original0.070mm first-layer thickness is retained: first deposition atZ0.500mm. Four overlay layers finish at nominalZ0.500,0.560,0.620,0.680mm. Original source scarf ramps within those layers are retained with the same offset. The normal source shutdown is retained with its Z parks offset+0.430mm.

All4433 original TopRing deposition moves retain their XY,E,F,width,acceleration,cooling and pressure-advance settings.4576 source-body commands were compared independently, allowing only Z+0.430mm and omitted object/progress wrappers. Native source retractions, unretractions, wipes and between-layer motion are retained. The first source unretraction is balanced by the loading-stage0.4mm retraction. No new layer, model geometry or substrate line is added.

The alignment drawing shows programmed geometry and nominal layer heights, not measurements of the printed bead. Successful operation also depends on the base remaining adhered and the printer retaining its position reference.
