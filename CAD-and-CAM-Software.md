# CAD Software for modifying the design files

**Note:** Please help! If you know of a simpler way to edit DXF files to scale the features, please send me a recipe.

LibreCad is **wildly** complicated for such a simple operation!

## Modifying the design files

The laser files are in DXF format, which is pretty universal for laser systems. 

If you already use an image editing program that can import DXF files, we recommend using that program.

If you don't already know how to edit DXF files, and if all you need to do is resize the holes and tab slots, LibreCAD is probably the simplest option.

<hr width="100%">

## Your laser software

The software provided with your laser cutter may have the ability to modify and save DXF files. 

For example, the software that comes with our laser (LaserCut, by Rabbit Laser) works very well for selecting and resizing holes and rectangles.

<hr width="100%">

## Lasercut

Lasercut (by Rabbit Software) is supplied with lasers sold by Rabbit laser, and is *very* easy to use.

* Start lasercut
* Select File->Import
* Navigate to and select the file to modify
* Click on the hole or rectangle to modify
* Select Draw->Size
* Type in the desired X and/or Y dimension
* Repeat for each feature to be changed
* Select File->Export
* Save the file

<hr width="100%">

## LibreCAD

[LibreCAD](http://librecad.org/cms/home.html) is an open-source and free software package.

When resizing polylines and tab slots, you need to provide a center reference. Click as close as possible to the center of the hole or tab rectangle when supplying a center reference.

### Resizing holes

* Open DXF
* Select Modify->Scale
* Click on the hole to Scale
* Select the "Continue action" arrow on the left sidebar
* Click on the exact center of the hole
* Ensure "Isotropic Scaling" is **selected**
* Enter multiplier (percent / 100) as X value
* Hit OK
* Save DXF

So for example, to change the hole size from 5.95mm (nominal) to 5.90mm, enter an isotropic scale of 5.95/5.90 = 0.991596639.

### Resizing slots

* Open DXF
* Select Modify->Scale
* Click on the rectangle to Scale
* Select the "Continue" arrow on the left sidebar
* Make sure Isotropic Scaling is **de**selected
* Enter multiplier (percent / 100) as X or Y value only
* Hit OK
* Save DXF

So for example, to change the slot height from 5.25mm to 5.20mm, enter a Y scale of 5.25/5.20 = 0.99047619.

Similarly X scale for tab slots which are oriented vertically.

<hr width="100%">

## QCAD

QCAD v3 has a freeware and Pro version. The freeware version of QCAD includes all the capabilities of the Pro version for the first 15 minutes of operation, and then you must exit and restart (or, if this annoys you, buy the Pro version, currently $35).

The resizing procedure is the same as for LibreCad.

<hr width="100%">

## AutoDesk Fusion 360(tm)

[Fusion 360(tm)](http://www.autodesk.com/products/fusion-360/overview) is available free to enthusiasts, hobbyists, start-ups, students, and educators. I'm told it's possible to import/modify/export a DXF file, but it's too complicated for normal humans to use.

AutoCad spent a lot of time making the interface fancy, and no time making it intuitive.

## Programs known not to work

* [Inkscape](https://inkscape.org/en/)

<hr width="100%">
