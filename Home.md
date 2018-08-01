Welcome to the CS_Rhino_Grasshopper_Template wiki!


# Description

This CityScope template project in Rhino/Grasshopper. This is a complete, generic project, which contains the minimal components, including scanning, calculation, and visualization. Anyone can run it out of the box by following the instruction in Wiki. 


# Run the Project

## Software requirement

Before running the project, you need the following software to be installed:
* [Rhinoceros](https://www.rhino3d.com/download) Version 5, SR12 or later, Windows only! (Grasshopper and plugins won't run properly in the Mac version. )
* [Grasshopper](https://www.rhino3d.com/download/grasshopper/1.0/wip/rc) Version 0.9.0076. Grasshopper is a visual programming plugin for Rhino. 
* [Firefly](http://fireflyexperiments.com/download/) Latest version. Firefly is a plugin for grasshopper to support webcam streaming. 
* [Python for Grasshopper](http://www.food4rhino.com/app/ghpython) Latest version. For running Python scripts in Grasshopper. 

## Getting Started

* Open Rhino file "CityScope_RH_GH_Template.3dm".

* Type "grasshopper" in the command line of Rhino window to open Grasshopper window.

* In Grasshopper window, open file "CityScope_RH_GH_Template.gh".

* Arrange the windows like the following screenshot. The Rhino main window is for the projection on physical CityScope table; The first floating viewport in the upper left is for showing the 3D geometry of the city on the vertical TV/monitor; The second and third floating viewports in the left is for camera calibration, which we will have separate session discussed later in this document. 
![file opened](https://github.com/CityScope/CS_Rhino_Grasshopper_Template/raw/master/wiki/Screenshot%202018-02-02%2016.47.43.png)

* In Grasshopper window, got to menu "View>Zoom>Zoom Extents". You will see the whole structure of the Grasshopper file. There are three main sections: "INPUT", "ANALYSIS", "OUTPUT". 
![grasshopper sections](https://github.com/CityScope/CS_Rhino_Grasshopper_Template/raw/master/wiki/Screenshot%202018-02-02%2016.56.12.png)

* In "INPUT" section, we have 3 input option for the city data. More details in the [Switch Input Data Source](#switch-input-data-source) session below. 

* In "ANALYSIS" section, we have the minimal example of visualizing a heat-map according to the distance. 

* In "OUTPUT" section, we have the 2D Lego grid visualization for projection, the 3D city visualization for vertical display, and the json text composer and sender to CityI/O server. 
![json text composer](https://github.com/CityScope/CS_Rhino_Grasshopper_Template/raw/master/wiki/Wiki_ScreenShot%20Annotations_json%20composer-01.png)
![sender to CityI/O server](https://github.com/CityScope/CS_Rhino_Grasshopper_Template/raw/master/wiki/Wiki_ScreenShot%20Annotations_json%20sender-02.png)


## Switch Input Data Source

User can simply select in the dropdown list in the "Input Option Selection" section under "INPUT" section for one out of three options to input the city data:
1) Option 1 - Text - A 2D grid text of building type ids;
2) Option 2 - WebCam SnapShot - A bitmap that allows you to use a snapshot of the camera stream, in case you don't have a physical table but wants to learn to calibrate the camera;
3) Option 3 - WebCam Steam - A webcam stream component which looks at the Lego color tags at the bottom of the CityScope table. This is default method. 
![input option selection](https://github.com/CityScope/CS_Rhino_Grasshopper_Template/raw/master/wiki/Screenshot%202018-02-03%2022.10.26.png)


## Camera Scanning Calibration

### Scanning Position Calibration

_To be updated..._

### Scanning Color Calibration
[Youtube Tutorial:](https://www.youtube.com/watch?v=BLoxzm5MD4Q)  
[![Scanning Color Calibration Youtube Tutorial](https://img.youtube.com/vi/BLoxzm5MD4Q/0.jpg)](https://www.youtube.com/watch?v=BLoxzm5MD4Q)

## 3D Projection Mapping

_To be updated..._


## Heatmap and Spatial Analysis

_To be updated..._


_Maintained by Ryan Yan Zhang @popabczhang._

