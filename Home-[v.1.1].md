# Welcome to the Fing-Fong wiki!

## About Fing-Fong
Fing-Fong is a ping pong game developed in C++ using [graphics library](https://www.cs.colorado.edu/~main/bgi/visual/) in the Visual Studio 2010 IDE and integrated with MATLAB using Engine API for C++ so that the game can be played using camera and color markers worn on fingers. The camera captured images are processed in MATLAB and coordinates of the finger are transferred form MATLAB workspace to C++ project using Engine API and hence supports two control modes - keyboard and camera.

## Environment
Setup the following software on your PC before using the repository,

1. Microsoft Visual Studio 2010
2. MATLAB R2015a
3. USB webcam hardware support package for MATLAB

To setup USB webcam hardware support package in MATLAB, follow the instructions given [here](http://in.mathworks.com/help/supportpkg/usbwebcams/ug/installing-the-webcams-support-package.html).

##  Setting up repository and file paths
1. Clone the repository.
2. Copy and paste the "FingFong.v.1.x" and  Project folder "MATLABdebugEnginex64.props" property page to "Documents\Visual Studio 2010\Projects"
3. Copy and paste "FingFong.v.1.x.MATLAB" to "C:\"
4. Open Visual Studio project file from the following path, "Documents\Visual Studio 2010\Projects\FingFong.v.1.x\bgi.sln"
5. Visual Studio screen will look like this,
![VSstartup](https://github.com/aniket-codedater/Fing-Fong/blob/dev-ani/wiki/VSstartup.png)
"game.cpp" has the main() function and other configurable settings.
6. Go to "View > Other Windows > Property Manager", check if the "MATLABdebugEnginex64.props" property sheet is available in the "Debugx64" dropdown folder
![propertyPage](https://github.com/aniket-codedater/Fing-Fong/blob/dev-ani/wiki/PropertySheet.png)
If it is not there, read through the troubleshooting section. //internal link
7. Open the "MATLABdebugEnginex64.props" property sheet and check,  

(__NOTE__ : The already changed property shall appear Bold faced)
![propertyMangater](https://github.com/aniket-codedater/Fing-Fong/blob/dev-ani/wiki/propertyManager.png)
    1. In the "VC++ directories > Executable directories", check if MATLAB bin folder path is correct or else change according to your computer. (It will be at the last)
    2. In the "VC++ directories > Include directories", check if MATLAB extern\include folder path is correct or else change according to your computer.
    3. In the "VC++ directories > Library directories", check if MATLAB extern\win64(or win32 depending on your MATLAB)\lib\microsoft folder path  is correct or else change according to your computer.
    4. In Debugging, check environment as PATH=($MATLABroot)\bin\win64
    5. In Linker, check that Enable Incremental Linking is set to NO and check the library path to Additional Library directories as in point 2.
    6. In Linker>Input, check that the following libraries are available,
libmx.lib;libmex.lib;libeng.lib;libmat.lib;
(Place semi-colon at the end of each library name if you add any)  
If all went well the MATLAB engine and Visual Studio are now linked.
8. If MATLAB is running on 64bit platform then Visual Studio should also build files on 64bit. The Visual Studio project can be checked for 32 or 64 bit in the menu bar beside "Debug" button. (green arrow)
If there is mismatch in the platform of MATLAB and Visual Studio and follow these steps,
Click on "Project > project-name properties (this will open Property Pages dialog box)> Configuration Properties > Configuration Manager > Click on drop down menu of "Active solution platform" > New > from drop down select x64 > close" and click OK. This will setup Visual Studio on 64 bit.  
__A detailed description of the steps 7 and 8 can be found on [my blog](http://codedating.blogspot.in/2015/07/integrating-matlab-and-visual-studio.html)__
9. In the 'cam=webcam', you can edit webcam(#) where # is the camera input you are using. The line can be found in "game.cpp" Ln 68 Col 262
![cam](https://github.com/aniket-codedater/Fing-Fong/blob/dev-ani/wiki/cam.png)
10. Run the program. Certain common problems are listed in the troubleshooting section //reference link

## Gameplay
1. Run the VS2010 project by clicking the green triangular button or "Debug > Start Debugging"
2. __Check the console window for the program status.__
3. "Loading token configuration" statement will be succeeded by MATLAB figures and GUI windows for thresholding the player token (uniquely colored object for tracking in order to play game say, some red, blue etc. ball or bottle cap).
4. The GUI can be used to adjust brightness, contrast, smallest area covered by the object and largest area covered by the object.
5. To feed in RGB thresholds, click on the webcam preview window "Token configuration", a snapshot is paused. Drag a rectangle on your token using mouse. This will threshold it. The binary image is shown on the right side of the window. If the binary of the token is good in shape and has less disturbance then click OK to save it or else keep adjusting other parameters.
6. The thresholds are loaded and the game starts now. Moving the token up and down moves the red bat up or down. (default red) and UP and DOWN arrow controls blue player. (default) Press any key to start game.
7. Press "ESC" the game will pause, then press "Y" to exit and "N" to continue.
8. Press "R" the game will pause, then press "Y" to restart and "N" to continue.

## Customizing
1. Ln 38 and Col 1 has controller selection of the player classes. You can alter them. "camera" for Camera and "keyboard" for Keyboard
2. You can check the class and change other attributes like name, color, size etc.
![custom](https://github.com/aniket-codedater/Fing-Fong/blob/dev-ani/wiki/customize.png)
## Controls

__Keyboard -__

Player 1

W    - up

S    - down

Player 2

UP   - up

DOWN - d

ESC  - Exit

R    - Restart