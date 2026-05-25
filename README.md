# VORON Trident sheet cornerstop

This is a 3d model for two similar approaches to dealing with the problem of how to quickly place a VORON trident build sheet.  If you're like me, you are impatient and find yourself replacing hot build sheets, and want to avoid burning your fingers... this design solves that by being a pice that goes around the back and left corner of the bed, making it much easier to slide the sheet in place and let it down quickly while staying centered on the plate.

This is designed around Misumi 2020-style extrusions and a VORON Trident 300 - if you have different extrusions or dimensions you will need to modify.

There are two designs here - one is a single-piece design that simply attaches to the rear extrusion. I found it worked for a time but eventually warped away from the bed with standard ABS.  With a more heat-tolerant or dimensionally stable filament it might be all you need though.

The second design is two-piece, part 1 attaches to the rear extrusion and part 2 attaches to the front-left.  You join them together with a screw  and a heat set insert. With the lengths adjusted so that there's just a bit of tension when cold, this seems to work well either cold or hot.  But it's fairly dimension-specific so you might need to adjust a bit and re-print.

These designs were all tested on ABS with standard VORON Spec parameters although you might do better with more infill or an even more heat-tolerant filament (the design contacts the hot build plate directly so may end up warping a bit with time.)

## BOM

### Single-piece

* 1 M3x8 SHCS or BHCS

### Two-piece

* VORON standard M3 threaded insers
* 3 M3x8 SHCS or BHCS


## Modifying

While STEP files are included, it's much easier to use the build123d based jupyter notebook to change the design - all the parameters are at the start so you can use that to slightly lengthen or shrink the various dimensions if your bed is not quite the same size as the one this design was tested on.  You will need to install build123d, and probably also will want VS code and the OCP_vscode extension - a ``requirements.txt`` file indicates the exact packages to install.  Note if you want to live dangerously you can just remove all the ``show`` calls and run it with just build123d.