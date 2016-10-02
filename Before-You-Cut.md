##Overview

<img align="right" src="images/CutTestPlateSmall.jpg" width="50%">

To compensate for variations in laser cutter accuracy and acrylic thickness, we supply a "cut test" panel that lets you select correct dimensions for your setup.

Your first step is to cut out the cut test panel, and determine the correct size for magnet holes and tab slots.

Then you will need to modify your local copies of the downloaded files, based on the results of the test cuts.

You only need to do this once at the beginning, and then every piece should snap together without glue.

<hr width="100%">

##Why modify the files

<img align="right" src="images/LaserSpotSize.jpg" width="50%">

All lasers have kerf, which is the amount of material removed to make a cut. It is analogous to the width of a slit made by a saw, due to the width of the blade.

Some laser software puts the kerf inside the cut path, while others put it outside, depending on whether the software makes the cutout accurate or the hole accurate.

For small features such as magnet holes, the kerf is a substantial fraction of the feature size, and we have no way of knowing the specifics of your laser.

For best results, you should modify your local copy of the cut files to suit your laser setup.

When you have correctly sized magnet holes and tab widths, all the pieces should snap together without glue.

<hr width="100%">

##Step 1: Cut out the test cut panel

<img align="right" src="images/CutTestPlateSmall.jpg" width="50%">

Cut out the file "CutTest.dxf" on your laser, using the same acrylic you will be using for optics holders.

When you have successfully cut the panel, make note of the laser settings you use.

Example: For our 80 watt laser, we use

```
Power: 100%
Speed: 10mm/sec
Air blow: On
```

<hr width="100%">

##Step 2: Find the optimal magnet hole size

<img align="right" src="images/MagnetOnPliersSmall.jpg" width="50%">

Place a 6mm magnet on one jaw of a pair of pliers, and try to press-fit it into the upper hole on the right-hand side of the cut test board (labelled 6.10mm). If you can draw the magnet out with the pliers, then this hole is too big.

<hr width="100%">

<img align="right" src="images/PressInMagnetSmall.jpg" width="50%">

Continue down the right-hand side trying to press-fit the magnet into hole after hole, until you find a hole where the magnet is firmly held by the acrylic and can't be drawn out using the pliers.

<hr width="100%">

<img align="right" src="images/PressCompleteSmall.jpg" width="50%">

Make note of the corresponding hole diameter.

Example: For our 80 watt laser, we use

```
Magnet Hole: 5.88mm
```

We determined that 5.90 is a little too lose, so we made the hole a tiny bit smaller. Make a ring or two and see what works for you.

<hr width="100%">

<img align="right" src="images/RemoveMagnetSmall.jpg" width="50%">

You can recover the magnet by pushing with a rod or small screwdriver.

<hr width="100%">

##Step 3: Find the optimal tab width

<img align="right" src="images/TabTest1Small.jpg" width="50%">

Press the piece labelled "slot test" (the smaller piece cut out from the middle of the cut test board) into the upper-most notch on the left-hand side of the board (labelled 5.85mm). The "legs" of the slot test piece should just reach the vertical line.

If the slot test piece would fall out, then this notch is too wide and you should try a narrower one.

<hr width="100%">

<img align="right" src="images/TabTest2Small.jpg" width="50%">

Continue down the left-hand side trying to press-fit the slot test into notch after notch until you find a slot where the test piece can be pressed firmly into the notch and won't fall out again.

Make note of the corresponding notch width.

<hr width="100%">

**Note 1:** If the legs of the test piece don't reach the vertical line, then the notch is too narrow.

**Note 2:** If one notch is loose but the next one is too tight, you can use a number that is in-between.

Example: For our 80 watt laser, we use

```
Notch width: 5.47mm
```

We determined that 5.45 is a little too tight because the pieces were too difficult to assemble and would sometimes break.

<hr width="100%">

##How to edit the files

The laser files are in DXF format, which is pretty universal for laser systems. 

If you already use an image editing program that can import DXF files, we recommend using that program.

If you don't already use an editing program, we have instructions for some of the popular packages here: [[CAD and CAM Software]]. Pick the one that seems easiest for you.

Try building a ring holder to start. Edit the file "HolderRing.dxf" using the instructions below, then cut and assemble one holder. If the pieces are too loose or tight, go back and adjust the magnet holes and tab widths as needed.

Continue adjusting and building until you get a good fit, then make note of the measurements you used.

This only needs to be done once, but when you get it right it will save you some grief and aggravation.

<hr width="100%">

##Changing magnet holes

<img align="right" src="images/ChangeMagnetHoles.jpg" width="50%">

Open a file, select each magnet hole in turn, and change the diameter to the value determined in step #2 above.

Rings have 3 magnet holes of \[initally\] 5.95mm around the circumference of the ring. Change these holes to the correct magnet hole diameter for your laser, and save the file.

Change the magnet holes in all files.

Holders have 2 magnet holes of \[initally\] 5.95mm in the base plate. These magnets help the base plate stick to a metal surface. Change these holes to be the correct magnet hole diameter for your laser, and save the file.

<hr width="100%">

##Changing tab widths

<img align="right" src="images/ChangeTabWidths.jpg" width="50%">

The tab slots are separate rectangles overlaid on the piece outline. You can change the rectangle width without affecting anything else on the piece.

Open a file, select each tab rectangle in turn, and change the small dimension to the value determined in step #3 above.

Note: Only change one dimension, the smallest. Sometimes it's the width and sometimes it's the height, depending on the rectangle orientation.

Change tab widths in all the holder files.

So for the ring holder and the clamp holder, there should be 1 rectangle of width 5.5mm in the middle of the base plate, and two rectangles of 5.5mm height in the side braces (the two triangular pieces). Change these rectangles to be the correct width (base plate) and height (side braces) for your laser, and save the file.

Go through all the files and adjust tab rectangles as needed.

<hr width="100%">

##What should I make?

[[Recommended Starting Optics Kit]]
