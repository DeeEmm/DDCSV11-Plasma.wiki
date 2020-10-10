## Installation

The Post processor is installed locally on the machine running Fusion 360.

To add the post processor to your machine you will need to copy the file to Fusion360s ‘post’ folder.

On a mac this resides in

```Users>MAC USERNAME>Library>Containers>com.autodesk.mas.fusion360>Data>Autodesk>Fusion 360 CAM>Posts```

You will need to make hidden files visible to be able to see the Library folder. You can either do this by pressing the OPTION key whilst viewing the ‘Go’ menu in Finder, or you can toggle the visibility of all hidden files by pressing ‘CMD + SHIFT + .’ whist in Finder.

On a windows machine the path is different (sorry cannot help you there)


## Basic Usage

- Make your 2D part in fusion 360
- Go to the manufacture page
- Create a setup using a plasma tool
- Select the paths you want to cut by clicking on the paths 
- Make sure that the cut direction arrows are on the outside of the workpiece (or the inside of holes)
- Right click on the operation and select post process
- Select personal posts from the source dialog
- Here you should see the post processor file you added above - DDCSV11-Plasma
- Change the settings for pierce height / pierce delay etc to suit your workpiece.
- Hit the OK button to create your Gcode.  

NOTE: Set WCS zero as 'stock box top' in setup. (top face of your object) This way when z probe measures face and zeros the Z axis, torch offsets will be correct.

## Spot Marking

The post processor includes a Spot Marking / Centre Punch / Hole Marking function that produces a small 'divot' at the centre location of the hole. This mark can then be used as an alignment aid when drilling. This is especially useful for small holes which are not possible to product on a plasma machine.

To use the Spot Marking option you will need to create a separate drilling operation for the holes. Choose a generic 3 axis machine for this. The tool is unimportant, any drill will do, but it is very important to make sure the WCS origin for all operations is set to the same WCS location as the plasma operation. Best practice is to use the 'Stock box point' at bottom left top of stock.

Also make sure that you drag / drop / create the operations so that the drilling operation is first in the list as each operation is processed in order as displayed. It is important to do your spot marking as the first operation as it prevents your part from being cut out and dropping through the grid before you have spot marked it.

- After the drilling operation has been generated change the operation type to 'cutting' otherwise you will get an error about compatibility
- Make sure that the parent folder ('Settings') is highlighted when you run the post processor to include all tool paths
- You will get a warning about multiple path and the WCS - this is normal (Refer note above)


## Configuration Parameters

### Cut Height

Height of torch above workpiece

### Pierce Delay

Time in milliseconds that the torch is held at the pierce height before moving to next location

### Pierce Height

Height of torch above workpiece for pierce operation

### Pierce Speed

Speed that torch moves from pierce height to cut height

### Post Flow Delay

Time in milliseconds that torch pauses after torch is turned off. 

### Probe Distance

Total distance that torch will move (on Z axis) when performing probe operation

### Probe Offset

Distance between torch normal position and probe switch triggered position 

### Probe Speed 

Speed of probe search operation

### Safe Height 

General safe height for G0 moves

### Spot Mark Duration

Length of time in milliseconds that torch is pulsed for Spot marking

### Plasma Torch Type

Pilot Arc / Scratch Start

What's the difference?

- Pilot Arc Torch will move to pierce height before initialising arc
- Scratch Start torch will initialise arc whilst still in contact with workpiece 

The scratch start torch initialises the arc directly after the probe routine before torch moves away from the workpiece to the pierce height

