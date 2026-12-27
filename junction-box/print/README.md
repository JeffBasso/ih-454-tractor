# Print plates

Plates are built by Bambu Studio from the STLs in `../exports/stl/`, never by hand.
Each STL already has its print orientation baked in (face down as designed).

| Plate | Parts | Notes |
|---|---|---|
| 1 | base.stl | Tree supports. 305 mm long, so it prints front to back on an H2C/H2D. |
| 2 | shell.stl | Tree supports. |
| 3 | lid.stl | No supports. |
| 4 | door.stl | Prints standing on end. Measure the real latch before printing. Print last. |
| 5 | back_comb, side_comb_left/right, keeper_left/right, tab_holder, hinge_plate, latch_cap_plate, tray_sleeve | Tree supports on the combs and keepers. |
| TPU | tpu_bumper, tpu_door_pad | Separate TPU plate. |

To build a plate, open the STLs in Bambu Studio (or slice them with the
bambu-printer MCP: `slice_stl` with `extra_stl_paths` for the rest of the
plate and `supports: "tree"` where noted), arrange, and slice.
`IH454 plates.png` shows the intended layouts.
