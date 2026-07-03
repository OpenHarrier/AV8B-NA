# OfficialOpenHarrierModel
This is the official FreeCAD Model for OpenHarrier.

As of this writing (July 3, 2026), we are using FreeCAD 1.1 (official stable release).  

## DISCLAIMER:\
This model (and any Harrier Model, for that matter) is not 100% perfect.  We've attempted to make the model as accurate as possible based on the very few dimensions that we've been able to curate.  Note that in some cases, dimensions are approximate as there have been multiple measurements made by multiple 
people that all differ from each other.  In those cases, we'd attempted to approximate to what "seems" 
to be the most realistic.  Everything else is interpolated based off of the known dimensions.  
Will it be a perfect match for a real Harrier cockpit?  No, but it should be close.  
I will also mention that the Razbam DCS Harrier cockpit has been used for reference and some of the interpolation, 
and it is known that the Razbam cockpit does indeed have some inaccuracies.  
For example, in the Razbam cockpit has the left and right side consoles flat and horizontal with respect to the floor.
This is known to be totally inaccurate.  In the real Harrier, these consoles are sloped back by 10 degrees down towards
the aft of the cockpit.  We've chosen to reflect the real cockpit in this respect and not the Razbam cockpit.

If you want to load the entire model with all of the sub-assemblies,
you should load the Master-OpenHarrier.FCStd file, which will load the entire model.  On my 20-core Intel i7, this takes just over 3 minutes to load!

## Directory structure:

* \OfficialOpenHarrierModel\
    * \Construction\
            This folder structure contains sub-folders of files exported from the FreeCAD model for the purposes of 3D printing or construction.
            Files are organized under sub-folders similiar to the prefixes.
        * \Arduino\
            This folder contains AS-IS Arduino code that I have used in my own cockpit.
        * \Blender\
            This folder will be used to contain Blender files for 3D rendering of visuals
        * \Screenshots\
            This folder will be used to save screenshots of the OpenHarrier model or 3D renders of the model (from Blender).
    

In the main folder, files are organized with the following name prefixes:  
Master-*.FCStd      = Master file.  Load this and you load the entire model.  
Section-*.FCStd     = Section file.  Load this and you'll load only the models used in that section.  
Panel-*.FCStd       = Panels.  
Instrument-*.FCStd  = Instruments, such as the standby flight instruments.  
Part-*.FCStd        = Models of parts, such as switches, OLED or LCD displays, or various sub-parts of a model so that they can be linked to multiple parts of the project.  


## KNOWN ISSUES:
* The UFC model is 20% larger than the real model.  This will be redone in the future to make it accurate.
* The structures for the left and right consoles are in the process of being refactored.
* The canopy ring is twice as thick as the real canopy ring - this was done to beef it up since mine is made from MDF and I wanted to protect it against being snapped. We will design 2 different versions of the canopy ring - one that can be fabricated to accurte dimensions from metal, and one that can be made via wood.
* GlareShield model is messed up and needs to be redone from scratch.  Something went "wrong" from conversions through older verions of FreeCAD, and now it must be redone to properly fix.


If you want to contribute to the OpenHarrier project, please reach out
to Jason at skystream172@gmail.com

