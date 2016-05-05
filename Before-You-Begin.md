Back to [[Home]]

Next [[Description of Components]]

##Overview

There are three ways to build this project. Choose one of the following:
<ol type="a">
<li>Adjust and tune local file copies to match your laser
<ul>
<li>The pieces will snap firmly together.</li>
<li>No glue is needed.</li>
<li>The kit is easy to adjust and change.</li>
<li>The hardware can be removed and reused.</li>
<li>The system is a joy to use.</li>
</ul></li>
<li>Use hot glue and/or epoxy glue
<ul>
<li>The pieces will be permanently fixed.</li>
<li>It's messy, and takes an extra step.</li>
<li>The hardware is fixed and can't be changed.</li>
<li>But the system *does* work.</li>
</ul></li>
<li>Immediately start laser-cutting
<ul>
<li>The pieces will be loose and wobbly.</li>
<li>The magnets will keep popping out.</li>
<li>The screws will be loose and slip in the holders.</li>
<li>You will be generally frustrated with the results.</li>
</ul></li>
</ol>

If you choose the third path above, you can skip these introductory notes and go directly to the Getting Started page.

We recommend the first path. It takes a little extra time at the beginning, and you'll have to learn how to modify the files, but once you do this building the rest of the project is quick and easy. Holders will snap firmly together without glue, magnets will stay in place, and screws will work smoothly and reliably.

##Why you should modify the files

All lasers have kerf, which is the amount of material removed to make a cut. It is analogous to the width of a slit made by a saw, due to the width of the blade.

The kerf is due to the spot size, which is the smallest hole that the laser can make. The spot size is partly determined by the particular lens used: near-focus lenses have a smaller spot size than far-focusing lenses.

The spot size is also determined by how the lens is focused on the target material: a slightly out-of-focus lens will cast a bigger spot than a tightly focused one.

Some laser software puts the kerf inside the cut path, while others put it outside, depending on whether the software makes the cutout accurate or the hole accurate.

For small features such as screw holes, the kerf is a substantial fraction of the feature size, and we have no way of knowing the specifics of your laser.

For best results, you can modify the cut files to suit your laser setup. When have the correct hole sizes for the magnets and screws, you can simply transfer these measurements to all the files.

The easiest way to find the right feature size is to make a test cut. If the hole is too big or too small, adjust the size by 0.1mm and try again.

##How to modify the files

The laser files are in DXF format, which is pretty universal for laser systems. Many image editing programs can read, modify, and save these types of files.

If you already use an image editing program that can import DXF files, we recommend using that program.

If you don't already have an image editing program, or if you don't know how to edit a DXF file in your program, we recommend using [Inkscape](https://inkscape.org/en/). It's free, and works on Windows, Linux, and Mac OS X.

The instructions in this section assume you are using Inkscape; if you make changes using another editing program, you'll have to adjust your actions as needed.

##Setting the laser power

Lasers are uncalibrated

Laser tubes get weak with age

Laser optics get smoky


##Magnet holes

The optics rings use cylindrical magnets 6mm x 6mm. 

## Screw holes

The holders use 


