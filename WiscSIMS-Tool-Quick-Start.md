Use **QGIS 3.44 or later in the QGIS 3 series**. Install **WiscSIMS Tool** through **Plugins > Manage and Install Plugins**.

## 1. Open your image

Put your reflected light image in a session folder. Open QGIS and drag the image onto the map.

<a href="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-01-image.png"><img src="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-01-image.png" width="640" alt="QGIS with the sample image loaded and listed in the Layers panel"></a>

## 2. Open WiscSIMS Tool

Choose **Plugins > WiscSIMS > WiscSIMS Tool**, then select **Preset**.

<a href="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-02-preset.png"><img src="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-02-preset.png" width="420" alt="The WiscSIMS Tool dock with the Preset tab selected"></a>

## 3. Create a spot layer

Under **Destination layer**, click **New layer…** and save `spots.shp` in your session folder.

<a href="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-03-layer.png"><img src="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-03-layer.png" width="420" alt="Destination layer controls and the New layer button"></a>

## 4. Set scale and spot size

Enter your image's **Pixel size**. If unknown, follow the separate [Pixel Size guide](https://github.com/wiscsims/wiscsims_tool/wiki/Estimate-Pixel-Size-of-the-image), then return here.

For a **10 µm** analysis spot, we recommend **Spot diameter = 12 µm** to allow about **20% extra margin** when choosing locations.

<a href="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-04-size.png"><img src="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-04-size.png" width="420" alt="Spot diameter set to 12 micrometers; the pixel size shown is for the example image"></a>

*The pixel size shown is an example. Use the value for your own image.*

## 5. Choose your first spot

Select **Point**, enter a **Spot comment** such as `spot-1`, and left click the image to add your first spot. To try again, click **Undo last edit**.

<a href="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-05-first-point.gif"><img src="https://raw.githubusercontent.com/wiscsims/wiscsims_tool/d0e49b6fde12b2f9c76b5ea639fc08c5dc52d1c7/img/readme/quick-start-05-first-point.gif" width="420" alt="Clicking the image once creates a saved point labeled spot-1; the blue circle shows the pointer"></a>

Choose **Project > Save As…** and save in your session folder. Keep the project, image and all spot layer files together.

For more features, see the [README](https://github.com/wiscsims/wiscsims_tool#usage).
