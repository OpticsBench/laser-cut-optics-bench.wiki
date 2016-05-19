# Design notes

This page describes some of the design decisions and why they were made.

Probably not of interest to the end user, but useful if you want to design a new holder or ring.

## Quick Start
    Magnet hole           : 5.95mm, for a 6mm magnet
    Holder screw hole     : 4.10mm, for M5/8 or 10-32 fine pitch.
    Holder screw clearance: 5.10mm, for M5 and 10-32
    Acrylic slot          : 5.70mm, for 1/4" acrylic actually 0.226" (=5.74mm) thick
    Laser diode           : 5.98mm, 6mm laser diode,slight friction fit

(Screw holes are not as critical, since the tap will ream them to size.)


### Measurements

All measurements should be in mm. Despite this excellent suggestion, most acrylic is sold in English units in the U.S., so there's some exceptions.

### Laser files

All laser files will be .DXF format, which seems to be the universal input format for dropcut machining.

All laser files import in the mm scale.

Each .DXF files should contain a single-component: one holder (4 pieces), one clamp holder (6 pieces), one ring (1 piece), and so on. We will not have a "full kit" file of 6 holders and 10 rings filling a blank sheet.

This makes it easier for us to tune and modify the files in the near term.

This allows the user to cut pieces out of scrap and unused bits of acrylic from other projects.

(And in particular, users may be able to get scrap pieces for free from the local sign shop.)

We might make "full kit" designs later on.

### Wiki pages

In order to prevent reader overload, wiki pages should have a "quickstart" section at the top, composed of an unordered list of single-line task descriptions. Example:

######Making a Holder Quick Start:
* Download the file
* Cut out a holder
* Tap the holes
* Snap together
* Insert screws
* (optional) Insert magnets to the base


### Acrylic

The project uses 1/4" cast acrylic with paper backing.

"Cast" acrylic laser cuts better than extruded.

Paper backing works better than plastic backing.

We discussed using other thicknesses and even tested 1/8" acrylic holders:
*The 1/4" plexi is much sturdier for the base holders
*The thicker plastic holds screw threads better
*The price is almost the same on eBay: $17 (1/8") versus $21 (1/4") for a 24"x24" sheet.
*Having both sizes would add complexity to the project.

It's important to keep project complexity at a minimum, so we decided to design pieces from 1/4" acrylic.

Several pieces of 1/4" acrylic were measured, and found to be 0.226" thick.

### Magnets

The project uses 6mm by 6mm cylindrical magnets. These were chosen to be longer than the acrylic is thick, so that magnets can be flush on one side and stick out a little on the other.

Sometimes it's useful to have the magnets stick out, and we don't envision a case where the magnets have to be flush on both sides.

We tested 4mm cylindrical magnets, and found that they were recessed on both sides of the acrylic (which might cause problems), and were a bit weaker than the 6mm size.

Several 6mm magnets were measured using a micrometer, and were found to be within 0.001" of their nominal values in both dimensions.

### Magnet holes

Several holes of various sizes were cut with the laser and measured using a set of precision-ground dowel rods.

A hole 0.05mm smaller than nominal gives a strong friction fit for the magnets, so the DXF files will use this as the nominal value for magnet holes.

(As an aside, the laser at the MakeitLabs hackerspace cuts holes 0.05 larger than spec, so when we cut discs we adjust the holes to be 5.90mm to compensate.)

### Screws

The project uses 5mm x 0.8 or 10-32 (fine pitch) cap-head screws, since the tap holes for each are almost identical.

The screws must be [black, magnetic] regular steel, and not [silver, slightly magnetic] stainless steel.

Length isn't critical. The screws should be at least 12mm long, 20mm is recommended.

### Screw Holes

ISO guidelines for M5-0.80 (coarse pitch) screw are clearance hole of 5.10mm         and tap hole of 4.20mm.
UNF guidelines for 10-32   (  fine pitch) screw are clearance hole of 4.90mm (3/16") and tap hole of 4.10mm.

These sizes are less critical, since the tap will ream the hole to the proper size.

