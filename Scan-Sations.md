# Manual Scan Station (scoPi)
* [Bill of Required Materials (BOM)](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=1395617692)
* [Raspberry Pi Setup Guide](https://github.com/dlx-designlab/Attune/wiki/Raspberry-Pi-Guide)
* [CAD Files](https://network80.autodesk360.com/g/projects/20200608305808376/data/dXJuOmFkc2sud2lwcHJvZDpmcy5mb2xkZXI6Y28uQU01N01Bd2RSMUNKeUE5akZLbDkxZw) (Fusion 360 Project)
* [User Manual Video](https://drive.google.com/open?id=1UGosltpiTTRVk1M68v4wk4j1CBHPzUI-)
* [User Manual and Protocol](https://drive.google.com/open?id=1hRV6o16Y17pR-OBHOM5mkdMGKWqtVYQa)


# Robotic Scan Station (Jetscope)
* [Bill of Required Materials (BOM)](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=661046889)
* [Asembly Breakdown](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=1798248355)
* [Raspberry Pi Setup Guide](https://github.com/dlx-designlab/Attune/wiki/Raspberry-Pi-Guide)
* [CAD Files](https://network80.autodesk360.com/g/projects/20200608305808376/data/dXJuOmFkc2sud2lwcHJvZDpmcy5mb2xkZXI6Y28uQU01N01Bd2RSMUNKeUE5akZLbDkxZw) (Fusion 360 Project)


## Assembly Manual:
### Pre-Assembly Fabrication
1. Laser Cutting and 3D Printing:
* 3d print PLA parts:  
  - [plate adaptor/spacer](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/plate-adaptor-spacer.stl)
  - [x-motor bracket](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/x-bracket.stl)
  - [y-motor bracket](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/y-bracket.stl)
  - [z-motor bracket](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/z-bracket.stl)
  - [z-axis microscope holder](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/z-axis-scope-holder.stl)
  - [z-axis microscope holder spacer](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/z-clamp-spacer.stl)
  - [limit switch spacer (x2)](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/limit-switch-spacer.stl)
  - [TOF range sensor mount](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/tof-sensor-mount.stl)  
  - [finger rest](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/finger_rest.stl)  
  - [enclosure bottom/base](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Bottom.stl)
  - [back wall](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Back-Wall-Jetson.stl)
  - [front frame right side](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Front%20Right%20External%20Slider.stl)
  - [front frame left side](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Front%20Left%20External%20Slider.stl)
  - [side panel left slider](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Left%20Slider.stl)
  - [side panel right slider](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Right%20Slider.stl)
  - [side panel left slider stop](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Left%20TopStop.stl)
  - [side panel right slider stop](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Right%20TopStop.stl)
  - [top compartment cover](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Top%20Cover.stl)
  - [top compartment frame](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Compartment.stl)
  - [side panel pins x2](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/side-panel-pin.stl)

  
* Laser-cut acrylic parts:
  - [hand rest / scope mount plate (5mm)](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Scope-Plate.dxf)
  - [bottom plate (3mm)](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Bottom-Plate.dxf)
  - [compatrment plate (3mm)](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Compartment-Plate-v2.dxf)
  - [phone/tablet rest plate (3mm)](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Front-top-panel.dxf)
  - [front cover plate (3mm)](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/Front-Bottom-panel.dxf)
  - [two side panels (3mm)](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/side-panels.dxf)
  - [electric assembly plate (3mm)](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/electric-assembly-jetson-plate-v2.dxf)

* Sand and drill 3D printed parts 
* Place Inserts (add a video and location images here)
  - z-bracket
  - main plate

2. Scope Stand
* Dissaembling Scope Stand (add images here)
* Scope Stand Base Plate Drilling - see [this scematic](https://github.com/dlx-designlab/Attune/blob/Hardware/schematics/Stand_Plate.PDF)
* Scope Stand Bottom Hole Milling - see [this scematic](https://github.com/dlx-designlab/Attune/blob/Hardware/schematics/Stand_Base_Machining.PDF)
* Scope Stand X-Bracket Holes Drilling + Tapping - see [this scematic](https://github.com/dlx-designlab/Attune/blob/Hardware/schematics/Stand_Base_Machining.PDF)

3. Soldering
* Solder X, Y Motor cables extensions
* Solder DC Splitter (add pictures)
* Solder USB Breakout to Stepdown Converter (add pictures)
* Solder Stepdown Input cable (add pictures)
* Solder Pi Shield DC Power cable (add pictures)
* Solder sensors to Grove cables (add pictures)
* [Flip the SDA and SCL pins of the grove connector on the Pi-GRBL-CNC shield](https://forum.protoneer.co.nz/viewtopic.php?f=22&t=7656)
* Solder DC input cable and connector to the splitter (add pictures)
* Solder Audio Jack and Socket (add pictures)
* Solder 5V Connector to PI CNC Shield (add pictures)
* Connect Cables to Green Connectors (add pictures)

4. Software
- Pi Software Installation
- Scope Firmware Update
- Pi and Electronics Assembly (add video / pictures)
- Scope Tip Diffuser Assembly (add pictures)
- TOF Sensor Holder Attachment (add pictures)

### Mechanical Assembly
1. Plate Adaptor Assembly  
A few words and comments about this step go here.  
Things to pay extra attention to, [links to files](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/plate.dxf) and anything else to makes this step clear.  
We can also make some important notes in **BOLD** or _italic_  

**Make sure square nuts are pushed in as far as possible, and that they are not at an angle**
![plate assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/Plate_Adapter_Assembly.gif)
2. Pre-Attach X,Y,Z Axis Motors to Brackets  
*This is just an initial assembly - the screws shouldn't be fastened tightly. A precise calibration will be performed later

![X motor assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/X_Motor_Assembly.gif)
![Y motor assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/Y_Motor_Assembly.gif)
![Z motor assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/Z_Motor_Assembly.gif)
3. Y-Bracket Assembly on Stand Base  
*The linear axis bars have a tight fit - they might require some jiggling to insert all the way.
*The central lead screw must be screwed in all the way. It might be a stuck in the beginning and the end - some pliers might be required.
*The set screws shouldn't be screwed in too tight. The torque required should be, more or less, half of the amount needed to unscrew the cap of a large bottle of water

![Y bracket assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/Y-bracket-Assembly.gif)
4. X-Bracket Assembly  
![X-Bracket assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/X_bracket_Assembly.gif)
5. Z-Bracket Assembly![Z-Bracket assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/Z_bracket_Assembly.gif)
6. Z-Axis Scope Holder Assembly
![Z-axis holder assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/Z-Axis_Scope_Holder_Assembly.gif)
7. Motors Fastening, Balancing and Manual Calibration ![Coupling positioning](https://github.com/dlx-designlab/Attune/blob/Hardware/img/Coupling_positioning_ON_MOTOR.jpg)  
8. Acrylic Frame to Metal Stand + Temp Sensor Attachment (add pictures) 
9. X, Y Limit Switches Assembly (add pictures)  
10. Mount DC and audio sockets to Enclosure Bottom (add pictures)  
11. Mount Mechanics to Enclosure Bottom Frame (add pictures)  
12. Attach Enclosure Back To Enclosure Bottom (add animation)  
13. Mounting Raspberry Pi (add pics / animation)  
14. Wiring Pi to Assembly (add pics)  
15. Fixing Scope in the Z-Axis Holder (add pics)  
16. TOF Sensor Mounting (add pics)  
17. Finger Rest Plate Assembly (add pics / animation)  
18. Calibrating Motors (add pics / video)  
19. Cable Management (add pics)  
20. Printing + Applying Labels (add pics)

### Enclosure Assembly
1. Glue Rail Guides to Acrylic Walls (add pics / animation)
2. Glue Front Rails together (add pics / animation)
3. Glue Front 2 front Acrylic Plates to rails (add pics / animation)
4. Glue Acrylic Walls to Base (add pics / animation)
5. Assemble Inner Drawer and Attach to back wall (add pics / animation)
6. Attach Top Cover (add pics / animation)
7. Slide in Front Rails (add pics / animation)
8. Insert Pins into side walls and front rails (add pics / animation)
![enclosure assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/enclosure-animation-full.gif )

## Calibration and QA:
The machine default settings are stored in the `Attune/scope_control_app/scope_settings.json` file. Use this file to optimize the default machine settings. 

To calibrate and check the machine works as expected, test it with several users (10-20).
Turn on the machine and connect a control device (Laptop, Tablet or Phone).  
For each user repeat the following steps on the pinky, ring, middle and index fingers on both hands:
1. apply mineral oil to the finger and place it all the way in the finger rest.
2. make sure the finger is relaxed and not pressed against the finger-rest.
3. make sure the user's elbow is resting on the table or on the chair arm-rest