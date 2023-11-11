Welcome to the FLO-2D-Rasterizor wiki!

Rasterizor is a quick mapping tool for FLO-2D output files.  The files should have a standard format with 4 columns ge, x, y, n.  These are grid element number, x coordinate, y coordinate, and n is the mapped value.  It could be water surface elevation, depth, velocity or time to depth.  A brief list of files that can be used are

depfp.out, depth.out, velfp.out, timeto1ft.out, and wselev.out.

All FLO-2D output files are listed and described in the Chapter 5 of the Data Input Manual. It is installed on your computer with the software.

To use FLO-2D Rasterizor, install the plugin and run it from the Plugin Menu or the Plugin Toolbar.

![image](https://github.com/FLO-2DKaren/FLO-2D-Rasterizor/assets/20424460/4a8ab74b-b8c1-4341-84cd-356cecb6f11d)

It requires the follwoing:

1. Input file from a finished FLO-2D run.
2. Coordinate Projection (defaults to project CRS).
3. Raster Layer Name.
4. Output Directory where the raster LayerName.tif files are stored. 
5. Style

![image](https://github.com/FLO-2DKaren/FLO-2D-Rasterizor/assets/20424460/0b362551-3e3b-465e-b07d-82adc2963eb2)

The style is automatically set as a linear distribution from the min to max value and given a color.

![image](https://github.com/FLO-2DKaren/FLO-2D-Rasterizor/assets/20424460/f5b03016-2c5b-42a1-9159-940a52a9703a)

It can be easily adjusted using the style editor.

![image](https://github.com/FLO-2DKaren/FLO-2D-Rasterizor/assets/20424460/8c4b6f3f-243f-44da-9d86-644198e4bd1d)

