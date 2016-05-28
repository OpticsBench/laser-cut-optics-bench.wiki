##Overview

The components are designed to snap together, however different laser cutters may not be exactly calibrated to one another or to the correct nominal dimensions recorded in our files. In order to calibrate your laser to our files, you'll have to take a little extra time at the beginning. We have provided a file CutTest.dxf, and recommend you start by laser cutting this file unmodified on your laser cutter.

Then you'll have to learn how to modify the files, but once you do this building the rest of the project is quick and easy. Holders will snap firmly together without glue, magnets will stay in place, and screws will work smoothly and reliably.

##Why you should modify the files

All lasers have kerf, which is the amount of material removed to make a cut. It is analogous to the width of a slit made by a saw, due to the width of the blade.

The kerf is due to the spot size, which is the smallest hole that the laser can make. The spot size is partly determined by the particular lens used: near-focus lenses have a smaller spot size than far-focusing lenses.

The spot size is also determined by how the lens is focused on the target material: a slightly out-of-focus lens will cast a bigger spot than a tightly focused one.

Some laser software puts the kerf inside the cut path, while others put it outside, depending on whether the software makes the cutout accurate or the hole accurate.

For small features such as screw holes, the kerf is a substantial fraction of the feature size, and we have no way of knowing the specifics of your laser.

For best results, you can modify the cut files to suit your laser setup. When have the correct hole sizes for the magnets and screws, you can simply transfer these measurements to all the files.

The easiest way to find the right feature size is to make a test cut. If the hole is too big or too small, adjust the size by 0.1mm and try again.

##How to modify the files

The laser files are in DXF format, which is pretty universal for laser systems. Many image editing programs can read, modify, and save these types of files. Read the descriptions in [[CAD and CAM Software]] and pick the path that seems easiest to you.

If you already use an image editing program that can import DXF files, we recommend using that program.




