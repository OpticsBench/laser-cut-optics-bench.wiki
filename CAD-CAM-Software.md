# Software for editing the DXF files

The supplied files are supplied in DXF ([Design eXchange Format](https://en.wikipedia.org/wiki/AutoCAD_DXF)), as this appears to be the format that most laser cutter software supports, and, if your laser cutter is the exception, DXF can be converted to any format. All the elements in the DXF files are represented as polylines.

As noted in the instructions, we cannot guarantee that the sizing of holes and other parts for force fit will cut the exact same way on your laser cutter as they did on ours. Our compromise is to provide the nominal sizes in the DXF files and a test cut so that you can re-size as necessary.

When scaling the holes, be careful to use the center of the hole as a scale reference to avoid problems with mis-alignment between parts.

If you are already an expert in [CAD](https://en.wikipedia.org/wiki/Computer-aided_design) software, you probably already have a favorite. If I haven't listed it below, I apologize. We have had luck with the following software packages.

Reviewing this list, if all you want to do is resize the holes and are not CAD savvy, I would recommend Inkscape as the simplest and most intuitive option.

## [CAM](https://en.wikipedia.org/wiki/Computer-aided_manufacturing) software provided with your laser cutter

The CAM software provided with our laser cutter has a simple CAD front end. This may be all that you need and should be your starting point.

## Inkscape

[Inkscape](https://inkscape.org/en/) is an open-source, free vector graphics program that can import and export DXF files within limits. Inkscape is _not_ CAD software. To scale a hole (or holes):

* Open the DXF in Inkscape
* Open the Transform dialog and select the Scale tab.
* Check the "Scale proportionally" and "Apply to each object separately"
* Select the holes to re-scale
* Enter the percentage to scale (desired size / measured size)
* Press apply
* Save and Close the DXF file.

You don't have to provide a center reference for the scaling operation, Inkscape uses the center of each object as the scaling reference.

Be aware that Inkscape does not always export DXF correctly. We have seen it add artifacts to the output file and not quite dimension things correctly.

## LibreCAD and QCAD

[QCAD](http://qcad.org/en/) was started as an open-source alternative to AutoCAD(tm). After QCAD v2, the program forked into two:
* [LibreCAD](http://librecad.org/cms/home.html), an open-source and free software package, and
* QCAD v3, also open-source, and which has a freeware and Pro version. The freeware version of QCAD includes all the capabilities of the Pro version for the first 15 minutes of operation, and then you must exit and restart (or, if this annoys you, buy the Pro version, currently $35).

I found it easy to find tutorials on YouTube for LibreCAD. QCAD would prefer you buy their book (an additional $35), however after walking through a set of LibreCAD tutorials, I did find the knowledge gained transferable to the QCAD program.

In order to resize the polylines that represent the hole in either program, you need to provide a center reference. I did so by creating a new layer (_centers_), and adding a horizontal and vertical line on the boundaries of the hole. The intersection of these lines then serves as the center of the hole for scaling.

* Open DXF
* Add Layer _centers_
* Select Constrain to Entity
* Select Line > Horizontal Line (length 10) at left boundary of hole on _centers_ layer
* Select Line > Vertical Line (length 10) at bottom boundary of hole on _centers_ layer
* Select Constrain to Intersection
* Select Modify > Scale
* Select hole as Object To Scale
* Continue
* Select intersection of added lines as Scale Reference
* Continue
* Make sure Isotropic Scaling is selected
* Enter multiplier (percent / 100) as X value
* Hit OK
* Save DXF

Some laser cutter CAM software may get confused by the extra layers. If this is the case for you, delete the _centers_ layer when done.

## AutoDesk AutoCAD(tm)

AutoCAD(tm) is a proprietary CAD program from AutoDesk. There is a free version of AutoCAD(tm) available to students and educators. However, as I am neither, I did not get to try this option. The advantage is that there is a lot of books, tutorials, and videos in support of the software.

## AutoDesk Fusion 360(tm)

Strange to put this into the list, as this is a 3D CAD tool, however if you also intend to explore 3D printing, this is an interesting option. [Fusion 360(tm)](http://www.autodesk.com/products/fusion-360/overview) is available free to enthusiasts, hobbyists, start-ups, students, and educators. The 3D modeling in Fusion 360(tm) is based on Sketches, which are 2D CAD models. I found it possible to import the DXF as a Sketch, manipulate it, and then re-export the result as a DXF.

To do so:
* Create a new Design File
* Create a new Sketch
* Select Insert > Insert DXF and browse for the DXF of interest
* Select the hole to modify
* Apply a Fix constraint to the center point of the 4 polyline arcs that make up the hole (this is the frustrating bit, as the centers are all coincident, if you get an odd result to the next step, go back and hit Fix a few more times)
* Dimension across the diameter of the hole
* Enter the new size
* Save the Sketch as a DXF (right click on the Sketch name and Save as DXF).
