# IH 454 junction box: build guide

Generated from the design's Build it tab (`build_it.tab.txt`). Sizes are in inches unless marked. The strength numbers in this design are estimates for single printed parts under steady loads; have someone qualified check the design before it goes on a tractor.

## Before you print

**Check the fuse box against the lid.** Before printing, check the fuse box's four corner bolt holes against the lid's: 6 in by 3-1/8 in, centre to centre.  
Measure the inner opening of its rubber gasket frame; the lid's wire opening is 5-5/16 in by 2.4 in and should match it.  
If either is off, change the lid's sizes first.

**Print the door standing on its end.** Print the door upright on one narrow end, as Build it lays it out, with a brim.  
That way the strap's pull on the catches runs along the layers; printed face-down they would peel off.  
The base, shell, lid and combs print flat as laid out.

**Check the latches against the catch.** The latch's stem and collar weren't dimensioned on its drawing, so they're estimated: stem about 0.48 in across, collar about 0.6 in across and 0.3 in long, its pin-side face about 0.94 in from the pin.  
When the latches arrive, measure them. The catch's slot is 0.55 in wide for the stem and its cup 0.72 in across for the collar; the collar has to be wider than the slot or it will pull through.  
The catch's depth out from the door, 0.5 in, sets how far the strap stretches: about 10% as drawn, just enough to keep it from shaking off. Change that one size to suit the real latch before printing the door.  
Just under the grip, each catch steps in to a 1.5 in head, so there's open room behind the pull tab's two wings for a gloved finger.

## What to buy

### Bought hardware (from the assembly)

| Qty | Part |
|---|---|
| 2 | Blue Sea Systems 2508 8-circuit terminal block |
| 12 | M4 x 12 button-head hex socket screw, ISO 7380, A2 stainless |
| 14 | M4 x 8.1 mm brass heat-set insert, for a 5.6 mm hole |
| 2 | M4 x 90 mm socket head cap screw, stainless |
| 2 | M3 x 8 button-head hex socket screw, ISO 7380, A2 stainless (tab holder) |
| 2 | M3 x 4 mm brass heat-set insert, for a 4.0 mm hole (tab holder) |
| 16 | M5 flat washer, ISO 7089, A2 stainless |
| 12 | M5 nylon-insert lock nut, DIN 985, A2 stainless |
| 8 | M5 x 25 button-head hex socket screw, ISO 7380, A2 stainless (2 get 2 mm cut off) |
| 4 | M5 x 35 button-head hex socket screw, ISO 7380, A2 stainless (tray bolts) |
| 2 | O-ring, 3.5 mm ID x 1.5 mm, Viton |
| 2 | Rubber T-handle draw latch, 1.52 in grip, 2.59 in overall with its bracket; only the rubber strap is used (buy 4 at about $2.80; 2 used, 2 spare) |
| 1 | TrueMods ACCEPSPWR0313 |
| 2 | Zerust-type adhesive vapor tab, 3/4 in square; peel and stick, or just slide in; replace about yearly |

### Materials and supplies

- **ASA filament, gray**: About 1,118 g (2.46 lb), plus supports, for: base, body, lid, tab holder, door, comb, comb side, comb keeper, hinge plate, spacer sleeve. ASA stands engine-bay heat and sun; PLA softens. The only spacer sleeves are four 8.5 mm ones under the tray bolts.
- **TPU 95A filament, black**: About 3 g, for: tpu bumper, door pad. Only for the bumpers and pads that take knocks; the seals stay silicone, because TPU takes a set under a constant squeeze.
- **3/16 in 316 stainless rod, 12 in**: One stock for all four rods: the two hinge rods and the two latch pivots. About 25 in in all, so three 12 in lengths. Cut with a hacksaw or abrasive disc.
- **1/16 in (1.6 mm) silicone rubber sheet, about 50A** × 1: For the three comb gaskets, cut on your laser from Build it's laser file. Laser only silicone here: neoprene, vinyl and PVC give off corrosive fumes that harm you and the machine.
- **3 mm EPDM or silicone O-ring cord, solid** × 1: About 28 in for the door groove and 27 in for the base groove; buy 1.5 m
- **Blue Sea 9217 jumpers, for 30 A terminal blocks** × 2: To tie neighbouring terminals together, for grounds or a shared feed; 2 packs
- **Silicone bands** × 2: Across each row of spare fuses
- **ATO/ATC blade fuses, assorted**: Up to 36 spares fit the door rack
- **Cyanoacrylate glue**: Only for joining the O-ring cord ends

Note: Buna-N (nitrile) 70A cord in 1/8 in (3 mm) also works for the seals inside the box.

### Printed parts

| Part | Material | Qty |
|---|---|---|
| base | ASA | 1 |
| body | ASA | 1 |
| comb | ASA | 1 |
| comb keeper | ASA | 2 |
| comb side | ASA | 2 |
| door | ASA | 1 |

STL and STEP files for each are in [`exports/`](exports/); a five-plate Bambu Studio project is in [`print/`](print/).

## Tools

- Soldering iron with a heat-set insert tip
- Hex keys: 2 mm (M3 button heads), 2.5 mm (M4 button heads) and 3 mm (M5 button heads and the long M4 cap screws; a long one for the hold-downs)
- 8 mm wrench for the M5 lock nuts
- Hacksaw and file (rods, and 2 mm off two M5 screws)
- Drill with 17/64 in and 1/4 in bits
- Bench vise or a clamp
- Small hammer
- Laser cutter (for the gaskets)

## Put it together

Watch it first: [assembly video](media/IH454%20junction%20box%20assembly.mp4) (about 74 s). Its captions use the same step numbers and titles as below.

### 1. Press in the base inserts

Press an M4 insert into each hole near the base's front corners, flush with the top.  
Press an M4 insert into each of the four holes beside the outer hinge knuckles, for the rod caps.

### 2. Mount the fuse box on the lid

Seat the fuse box's gasket on the flat middle of the lid's raised riser and feed its wires down through the opening.  
Bolt each corner with an M5 × 25 mm button-head screw: washer on top; under the lid, a washer and lock nut, so the bolt ends about flush with the nut.  
Tighten evenly so the gasket squeezes all round.  
Land the main feed on the fuse box, never on a strip terminal.  
Do this on the bench, before the lid goes on.  
Also roll an M4 O-ring into the pocket under each front corner of the lid for the hold-down screws.  
Heat-press two M3 x 4 mm inserts into the small holes under the lid's front edge. Then fix the vapour tab holder there with two M3 x 8 button-head screws through its ears, open end toward the front. No glue: it unscrews if it ever needs replacing.

### 3. Bolt the base to the tray

Drill the battery tray with a 17/64 in bit through the base's four holes.  
Bolt it down with M5 × 35 mm button-head screws, heads in the counterbores. The short collar under each hole drops into the tray's hole and centres the thinner bolt.  
Under the tray: an 8.5 mm printed sleeve, then a washer and lock nut, so the bolt ends about flush with the nut.  
The collars and sleeves assume a tray about 1/8 in thick; if yours is thicker, sand the collar shorter than the tray and print shorter sleeves.  
Keep the centre drain hole clear of the tray so water can run out.

### 4. Seat the base seal

Press the O-ring cord into the groove on the base's top: along the back and both ends, stopping under the front columns.  
Cut it to length; a dab of cyanoacrylate glue joins the ends.

### 5. Cut the hinge rods

Cut two pieces of 3/16 in stainless rod to 10-13/16 in; all four rods in the box are this one size.  
File the ends smooth and slightly rounded.

### 6. Hinge the shell to the base

Line up the shell's two back knuckles between the base's three.  
Push a rod through until it sits just inside both outer knuckle ends.

### 7. Cap the back hinge rod

Screw a round cap plate over each end of the back rod with an M4 × 12 mm button-head screw.  
The caps stop the rod walking out; their holes go right through, so a stripped insert can be drilled out and bolted.

### 8. Push in the tip-back bumpers

Push a TPU bumper into each hole near the back wall's top corners until its barb clicks through.  
They land first when the box is tipped back.

### 9. Press in the shell inserts

Press M4 inserts into the two back corner bosses, the two comb pillars beside the back slot, and the pillar in front of each end-wall slot.

### 10. Screw on the terminal strips

Do this before the back comb and lid go on, reaching in from the open top behind the rail.  
At each strip's inner end, push an M5 × 25 mm button-head screw through the strip and the rail; behind the rail, fit a washer and a lock nut.  
At its outer end, take another M5 × 25 mm screw, cut 2 mm off and file the end, so the lock nut can start on it beside the column; push it through from behind the rail, head in its recess, and run a washer and lock nut onto it with an 8 mm wrench from the side, past the column.  
Snug only: the strips crack if overtightened.

### 11. Fit the gaskets into the combs

Laser the three gaskets from the silicone sheet.  
On the bench, slide each into its comb's thin pocket, slits lined up with the finger gaps, and press its front strip over the small pegs on the jaw wing.  
No glue: the pegs hold it in line as the comb drops in, then seat in dimples in the wall.

### 12. Lay in wires and fit the back comb

Lay the wires in the back slot under the gap that fits them: up to three 14 AWG in each small gap, two 10 or 8 AWG in each medium one, a small bundle in the centre.  
With its gasket hung on its pegs, drop the comb straight down over them, flanges outside the wall, fingers seating in the sill groove.  
Two M4 × 12 mm button-head screws only stop it lifting.  
Outside, leave each tractor wire a loop near the hinge so the box can tip back.

### 13. Fit the side combs

Slide each side comb down into the front of its end-wall slot, fingers pointing back.  
Screw it to the pillar in front with one M4 × 12 mm button-head screw.  
Fit both, even where no wires enter, so that end stays closed.

### 14. Feed side wires and drop in keepers

Drop each wire down the channel behind the comb and slide it forward into its gap through the gasket slit, one level at a time.  
Drop the keeper into the channel, groove over the finger tips, gasket's back flap into its pocket.  
No screw: the lid sits on its top and holds it. To add a wire later, take the lid off and lift the keeper out.

### 15. Screw the lid down

Set the lid, with its fuse box, on the rim; it holds the keepers down.  
Fit an M4 × 12 mm button-head screw in each back corner.  
Push each M4 × 90 mm cap screw down a front corner, through its O-ring, and thread it into the base insert.  
Tighten evenly until the base seal is squeezed. To tip the box back, back both out until they stop at their O-rings.

### 16. Fit the latch cap inserts and ream the pivot bores

Press an M4 insert into the hole in each outer latch ear's cap socket, just behind the rod.  
Run a 3/16 in reamer or drill through each ear's pivot bore by hand, from the outer ear, so the 3/16 in rod turns freely; no sleeves, the rod runs in the plastic.

### 17. Seat the door seal

Press the O-ring cord into the groove on the door's inside face, all the way round.  
Butt the ends together at a bottom corner with a dab of glue.

### 18. Fit the door bumper pads

Press a TPU pad onto the flat top of each catch ramp, pegs into the holes.  
The open door lies on these on the tray.

### 19. Slide in the vapour tabs

Use Zerust-type adhesive vapor tab(s), 3/4 in square; peel and stick, or just slide in; replace about yearly.  
With the door down, reach in under the header across the top of the opening: the holder's two pockets open toward you. Slide one tab flat into each until it stops; the grille under them lets the vapour into the box.  
When the door closes, its inner lip sits right in front of the pockets, inside the seal, so the tabs can't come out even without their adhesive.

### 20. Hang the door

Line up the door's knuckles between the base's three front knuckles.  
Push the second rod through, then cap both ends with M4 × 12 mm button-head screws as at the back.

### 21. Pin on the latch straps

Take each rubber T-handle latch off its steel bracket; drill out its rivet if needed. Keep only the rubber strap.  
If its loop's hole is smaller than 3/16 in, drill it out to 3/16 in. Check the loop slides between the ears; they're 0.85 in apart.  
Cut two pieces of 3/16 in stainless rod to 1-5/8 in.  
Hold the strap's loop between the ears and push the rod in from outside, through both ears, until it stops.  
Drop the cap plate into its matching socket in the outer ear, over the rod's end, and screw it down with an M4 × 12 mm button-head screw; it sits flush and can't turn.

### 22. Load the spare fuses

Press fuses blades-first into the door rack.  
Stretch a silicone band along each row's groove.  
To latch, close the door, pull each strap forward by its grip, drop its stem down the catch's slot and let the collar settle into the round cup on the catch's face. The grip only pulls; the collar holds it shut.

## Pictures

Renders of the key details are in [`images/`](images/), and an animation of the latches, door and tip-back is in [`media/`](media/).
