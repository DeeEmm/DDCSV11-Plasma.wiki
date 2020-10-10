# Basic Usage


## General

- Copy this file to your Fusion360 'Post' folder on your local machine
- Select DDCSV Post processor in CAM setup within Fusion 360
- Adjust parameters in post processor parameters drop down to suit.

## Parameters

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

