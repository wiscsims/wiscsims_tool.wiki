# WiscSIMS Tool Quick Start

### Creating QGIS project file
For the SIMS session at the WiscSIMS, we need QGIS project files which includes sample image and locations of SIMS spot. 


For each plug/sample mount, at least one reflected light image is required.

> Create a new folder for SIMS session, and copy reflected light images to the folder. From now on, we will call this folder “SIMS folder”.

#### Step-by-step instruction
1. Open QGIS

1. Create a blank project (Project > New) and save it to the SIMS folder.
![create a project file][images/image001.png]

1. Drag & Drop the reflected light image from the SIMS folder to the canvas (main white blank space in QGIS application).


1. Activate WiscSIMS Tool by clicking plugin button in the Toolbar.

1. Select “Preset” tab in the WiscSIMS Tool widget.


1. Create a new vector layer for preset points by clicking “New” button in the “Layer” section and save it to the SIMS folder. This process creates shape files with different extension (.cpg, .bdf, .prj, .shp, .shx). We need all of them.

1. Type in pixel size of placed image. If you do not know the pixel size of the image, please leave it as is.


1. Select “Point” in the “Preset Mode” section.


1. Modify comment as you like. Comments are like IDs for SIMS spots.  


1. Click on the image to select SIMS spots.

Please avoid edges, cracks and structures (black dots). They may affect quality of data.


You can find more details of the plugin in the [readme](https://github.com/wiscsims/wiscsims_tool#usage) of plugin’s GitHub page.



