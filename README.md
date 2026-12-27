# IH 454 tractor

Restoration work on a 1973 International Harvester 454 (C-157 gas engine, 12 V negative ground): parts designed, printed and wired along the way.

## Junction box

![IH 454 junction box: latches release, the door drops and the shell tips back](junction-box/media/IH454%20junction%20box%20preview.gif)

**Video:** [IH454 junction box.mp4](junction-box/media/IH454%20junction%20box.mp4) (27 s, 1080p)

**Assembly video:** [IH454 junction box assembly.mp4](junction-box/media/IH454%20junction%20box%20assembly.mp4) (about 74 s, 1080p). All 22 steps of the [build guide](junction-box/BUILD.md), in order, numbered to match.

A sealed, 3D-printed electrical junction box that sits in the battery bay, beside the battery. The fuse/relay box mounts on the lid. Inside there are two terminal strips on a centre rail. A drop-down door has a rack for 36 spare fuses and is held shut by two rubber T-handle latches. With the latches undone, the whole shell tips back on a hinge so you can work on the wiring. Wires come in through slotted combs with silicone gaskets, and the door and base seal with O-ring cord. It's about 11.5 × 4.3 × 3 in, plus the lid.

- **Build guide:** [junction-box/BUILD.md](junction-box/BUILD.md): parts list, tools and all 22 assembly steps
- **Print files:** [junction-box/print/](junction-box/print/): a Bambu Studio project with five plates (base, shell, lid, door, small parts) and a layout picture
- **STL / STEP:** [junction-box/exports/](junction-box/exports/): one per printed part, plus the full assembly as STEP
- **Laser files:** [junction-box/laser/](junction-box/laser/): DXF outlines for the three silicone comb gaskets
- **CAD source:** [junction-box/model/](junction-box/model/): the Partdown files the design is built from, plus its strength tests
- **Renders:** [junction-box/images/](junction-box/images/)

### Key bought parts

| Part | Notes |
|---|---|
| **TrueMods ACCEPSPWR0313** fuse/relay box (12 V, blade fuses) | 6.5 × 3⅝ × 3⅛ in, with a 6 × 3⅛ in bolt pattern. It's surface-mounted on the lid, with its gasket over the wire opening. The lid's bolt slots and opening are sized to this box. For a different box, change the lid's `slot_pitch`, `slot_y`, `cut_len` and `cut_wid` before printing. |
| 2 × Blue Sea Systems 2508 terminal block | 8 circuits, 30 A |
| 2 packs of Blue Sea 9217 jumpers | to tie neighbouring terminals together |
| Rubber T-handle draw latches | only the rubber strap is used, pinned to ears on the lid. Buy 4: 2 are used and 2 are spares. |
| 3/16 in 316 stainless rod | three 12 in lengths, for the two hinge rods and two latch pivots |
| Stainless screws (button heads are ISO 7380) | M5 × 25 (8), M5 × 35 (4, tray bolts), M4 × 12 (12), M4 × 90 socket head (2, captive hold-downs) |
| M4 brass heat-set inserts, M5 nylon lock nuts and washers | |
| 3 mm (1/8 in) solid O-ring cord | EPDM, silicone or Buna-N, for the door and base seals |
| 1/16 in silicone sheet | for the laser-cut comb gaskets |
| 3/4 in adhesive vapour-corrosion tabs (Zerust type) | in a holder under the lid; replace about once a year |

The full list with quantities is in [BUILD.md](junction-box/BUILD.md).

### Print notes

- **Material:** ASA for the box; about 1.1 kg in total, plus supports. TPU 95A for the bumpers and door pads, about 3 g.
- **Walls and infill:** most structural parts use 4 walls. Plates are built by the slicer from the STLs; see junction-box/print/README.md.
- **Orientation:** every part is laid on a chosen face. The door prints standing on its end, so the latch pull runs along the layers; use a brim.
- **Supports:** tree supports for the base, shell, door, combs and keepers.
- **Before printing:** check the fuse box's bolt holes against the lid. Measure your actual latches before you print the door, because the catch is sized from a drawing.
- A PETG dry run is a good idea before committing to ASA.

### Strength caveat

The design includes simple strength tests of the latch catch and lid ears, all passing with safety factors of about 5 to 8. These are estimates for a single printed part under steady loads. They don't cover screws, heat-set inserts, creep, vibration or impact. Have someone qualified check the design before relying on it on a tractor. Use at your own risk.

## License

The design files are licensed under [CC BY-SA 4.0](LICENSE). International Harvester manuals are not included; they're copyrighted by their owners.
