# CKUI Wiki Home
## Version 1.330
### Author: Arnaud Cassone © Artcraft Visuals
This is the home page of the CKUI Wiki documentation. Here you will find information about the CKUI System, its modules, and how to use them effectively in your interactive projects.
The CKUI System is designed to provide a flexible and user-friendly interface for building interactive installations using TouchDesigner. 
It includes support for various input devices, such as Leap Motion, Kinect, and more.

## How it Works
It leverages a modular architecture, with automatic management of UI components based on the current parts added to the project. 
This allows for easy customization and scalability, making it suitable for a wide range of applications, and using one manageable interface.
With the 3 main pillars being Content, UI, and System, the CKUI System ensures a seamless integration of content management, user interaction, and system operations.

## Guides

- [**Installation**](https://github.com/CraftKontrol/CKUI/wiki/Installation) - Install a project in a venue, step by step
- [**Create a scene**](https://github.com/CraftKontrol/CKUI/wiki/Create-a-scene) - Make a new scene from the Template

## Modules

- [**ProjectManager**](https://github.com/CraftKontrol/CKUI/wiki/ProjectManager) - Module for managing project dependencies, configurations, and repositories
- [**UI**](https://github.com/CraftKontrol/CKUI/wiki/Ui) - User interface module for interactive controls and displays
- [**ContentManager**](https://github.com/CraftKontrol/CKUI/wiki/Content-Manager) - Module for managing and organizing content within the CKUI system
- [**System**](https://github.com/CraftKontrol/CKUI/wiki/System) - Core system module for fundamental CKUI operations
- [**Output**](https://github.com/CraftKontrol/CKUI/wiki/Output) - Module for handling output configuration and display management
- [**Rendering**](https://github.com/CraftKontrol/CKUI/wiki/Rendering) - Module for rendering pipeline and visual output processing
- [**WebLogger**](https://github.com/CraftKontrol/CKUI/wiki/WebLogger) - Module for web-based logging and monitoring
- [**Sensors**](https://github.com/CraftKontrol/CKUI/wiki/Sensors) - Module for sensor input integration and data processing
> - [**Kinect Azure**](https://github.com/CraftKontrol/CKUI/wiki/Kinect-Azure) - Module for Kinect Azure integration
> - [**Multi Lidar**](https://github.com/CraftKontrol/CKUI/wiki/MultiLidarAreaBlob) - Module for Multi Lidar sensor integration
> - [**Leap Motion**](https://github.com/CraftKontrol/CKUI/wiki/Leap-Motion) - Module for Leap Motion: palms and rigged 3D hands
> - [**Multi Touch**](https://github.com/CraftKontrol/CKUI/wiki/Multi-Touch) - Module for touch screens and TUIO trackers
> - [**Serial**](https://github.com/CraftKontrol/CKUI/wiki/Serial) - Two-way link with an Arduino or ESP32: Bluetooth, USB, network
- [**Audio**](https://github.com/CraftKontrol/CKUI/wiki/Audio) - Module for audio input and processing
> - [**StereoEngine**](https://github.com/CraftKontrol/CKUI/wiki/Stereo-Engine) - Module for threading stereo audio processing
- [**External**](https://github.com/CraftKontrol/CKUI/wiki/External) - Component to save, version and document the modules as .tox files



## Getting Started

### Main Interface
![video of interface overview topmenu](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_Main_Interface.gif)
<br/><br/>

The main interface of the CKUI System provides access to all modules and settings.
From here, you can configure your project, manage content, and set up input devices.
It automatically adapts to the components added to the project.
All CKUI modules appear on the top menu bar for easy access.
> note: the Perform tab is used to switch to a clean performance mode, hiding all UI elements for a maximum performance. Its button locks the mouse on the output, F5 releases it: see [UI](https://github.com/CraftKontrol/CKUI/wiki/Ui).

### Scene Selection
![video of scenes selection](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_Scene_Selection.gif)
<br/><br/>

Once a scene is selected from the main interface, the properties tab will display the relevant parameters for that scene.
You can adjust settings, manage content, and configure input devices specific to the selected scene.

### Open on a projector / monitor
![video of output monitor projector](https://github.com/CraftKontrol/CKUI/wiki/images/CKUI_Output_Module.gif)
<br/><br/>

Go to the Output tab in the main interface.
From there, you can select the desired projector / monitor output.
> note: Refer to the Output module documentation: 
[Output](https://github.com/CraftKontrol/CKUI/wiki/Output).




## Troubleshooting
If you encounter any issues while using the CKUI System, refer to the troubleshooting sections inside each module documentation.    
Here are some common problems and their solutions:
- **the monitor is black:** Check the power supply and connections. Turn on the computer.
- **the projector is black:** Go to the Output tab and ensure the correct projector output is selected and opened.
- **the Kinect is not detected:** Ensure that the Kinect device is properly connected and powered on.
- **the Leap Motion is not detected:** Ensure that the Leap Motion device is properly connected and powered on.
- **lidar sensors are not detected:** Ensure that the Lidar devices are properly connected and powered on.
- **performance issues:** Close unnecessary applications and processes to free up system resources.





