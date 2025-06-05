# Manual Scan Station (scoPi)
* [Bill of Required Materials (BOM)](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=1395617692)
* [Raspberry Pi Setup Guide](https://github.com/dlx-designlab/Attune/wiki/Raspberry-Pi-Guide)
* [CAD Files](https://network80.autodesk360.com/g/projects/20200608305808376/data/dXJuOmFkc2sud2lwcHJvZDpmcy5mb2xkZXI6Y28uQU01N01Bd2RSMUNKeUE5akZLbDkxZw) (Fusion 360 Project)
* [User Manual Video](https://drive.google.com/file/d/19V6YjqIO9Dcj4u38s-JsQ6eoL3Pavzhs/view?usp=sharing)
* [User Manual and Protocol](https://drive.google.com/open?id=1hRV6o16Y17pR-OBHOM5mkdMGKWqtVYQa)


# Robotic Scan Station (Jetscope)
* [Bill of Required Materials (BOM)](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=661046889)
* [Asembly Breakdown](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=1798248355)
* [Raspberry Pi Setup Guide](https://github.com/dlx-designlab/Attune/wiki/Raspberry-Pi-Guide)
* [CAD Files](https://network80.autodesk360.com/g/projects/20200608305808376/data/dXJuOmFkc2sud2lwcHJvZDpmcy5mb2xkZXI6Y28uQU01N01Bd2RSMUNKeUE5akZLbDkxZw) (Fusion 360 Project)
* [User Manual Video](https://drive.google.com/file/d/1yAVraUFkxRUR8yATZ_c8vqq2JK2-e5Ab/view?usp=sharing)



## Assembly Manual
Detailed Photos can be found [here](https://photos.app.goo.gl/Vhz6LPEAj7ewaac58)
### Pre-Assembly Fabrication
1. Laser Cutting and 3D Printing:
* 3d print PLA parts:  
  - [plate adaptor/spacer](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/plate-adaptor-spacer.stl)
  - [x-motor bracket](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/x-bracket.stl)
  - [y-motor bracket](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/y-bracket.stl)
  - [z-motor bracket](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/z-bracket.stl)
  - [z-axis microscope holder](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/z-axis-scope-holder.stl)
  - [z-axis microscope holder spacer](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/z-clamp-spacer.stl)
  - [limit switch spacer (x2)](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/limit-switch-spacer-V2.stl)
  - [TOF range sensor mount](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/tof-sensor-mount.stl)  
  - [FTDI Board Adapter](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/FTDI-Adapter.stl)
  - [finger rest](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/finger_rest.stl)  
  - [enclosure bottom/base](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Bottom.stl)
  - [back wall](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Back-Wall-Jetson.stl)
  - [front frame right side](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Front%20Right%20External%20Slider.stl)
  - [front frame left side](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Front%20Left%20External%20Slider.stl)
  - [side panel left slider](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Left%20Slider.stl)
  - [side panel right slider](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Right%20Slider.stl)
  - [side panel left slider stop](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Left%20TopStop.stl)
  - [side panel right slider stop](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Right%20TopStop.stl)
  - [top compartment cover](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Top%20Cover.stl)
  - [top compartment frame](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Compartment.stl)
  - [side panel pins x2](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/side-panel-pin.stl)
  - [temperature sensor](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Temp_sensor_support.stl)
  - [step down support](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/StepDown_support.stl)
  
* Laser-cut acrylic parts:
  - [hand rest / scope mount plate (5mm)](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Scope-Plate.dxf)
  - [bottom plate (3mm)](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Bottom-Plate.dxf)
  - [compatrment plate (3mm)](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Compartment-Plate-v2.dxf)
  - [phone/tablet rest plate (3mm)](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Front-top-panel.dxf)
  - [front cover plate (3mm)](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/Front-Bottom-panel.dxf)
  - [two side panels (3mm)](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/side-panels.dxf)
  - [electric assembly plate (3mm)](https://github.com/dlx-designlab/Attune/blob/master/Hardware/cad_files/electric-assembly-jetson-plate-v2.dxf)

* Sand and drill 3D printed parts 
* Place 6 Inserts in the following parts:
  - z-motor-bracket fastner hole
  - z-axis scope holder fastner hole
  - main plate limit switches mounting holes (4 inserts)  
  - ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/36.jpg)
  - ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/37.jpg)


2. Soldering
* Solder X and Y Motor cable extensions (~30cm 4 core cable)
  ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/38.jpg)
* Make/Solder the DC Power Splitter
  ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/39_01.jpg)
  ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/39_02.jpg)
* Solder sensors to Grove cables  
  ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/40.jpg)
* Solder i2c cable to CNC shield.   
  IMPORTANT: [Flip the SDA and SCL pins of the grove connector on the Pi-GRBL-CNC shield](https://forum.protoneer.co.nz/viewtopic.php?f=22&t=7656)
  ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/41.jpg)
* Solder the 3x2 header pins to the CNC board (add image).
* Solder Reset Button / Solder Audio Jack and Socket
  ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/42.jpg)
* Re-Solder the header pins on the CNC shield > Modify TX/RX pins on the CNC sheild not to touch the header pins on the jetson (as the Jetson TX/RX pins scramble the data). Solder 2 female jumper-wires to those pins to be attached to a FTDI (TX/RX to USB) converter.  
  :warning: IMPORTANT: Double-check the jumper position on the FTDI converter is on the 3V logic pins:  
  ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/43.jpg)
* Put together the Jetson and the CNC Shield assembly on the "Electric Assembly" acrylic plate.
* Connect Cables to the CNC shield green connectors
  ![Step](https://github.com/dlx-designlab/Attune/blob/master/img/44.jpg)
* For RapbperryPI/Jetson-Nano Only: Solder 5V Connector to PI CNC Shield (add pictures)
* For RapbperryPI/Jetson-Nano Only: Solder USB Breakout to Stepdown Converter (add pictures)
* For RapbperryPI/Jetson-Nano Only: Solder Stepdown Input cable (add pictures)
* For RapbperryPI/Jetson-Nano Only: Solder Pi Shield DC Power cable (add pictures)
* For RapbperryPI/Jetson-Nano Only: Solder DC input cable and connector to the splitter (add pictures)

3. Software
- Setup the [Jetson](https://github.com/dlx-designlab/Attune/wiki/Nvidia-Jetson-Guide) or the [Pi](https://github.com/dlx-designlab/Attune/wiki/Raspberry-Pi-Guide)
- [Update the G-Scope Firmware](https://github.com/dlx-designlab/Attune/wiki/G-Scope-Manual)
- Scope Tip diffuser Assembly (add pictures)
- Pi and Electronics Assembly (add video / pictures)
- TOF Sensor Holder Attachment (add pictures)

### Mechanical Assembly
1. Scope Stand Prep
* Dissaembling Scope Stand
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/01.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/02.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/03.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/04.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/05.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/06.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/07.jpg)

* Scope Stand Bottom Hole Milling - see [this scematic](https://github.com/dlx-designlab/Attune/blob/master/Hardware/schematics/Stand_Base_Machining.PDF)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/08.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/09.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/10.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/11.jpg)

* Scope Stand Base Plate Drilling - see [this scematic](https://github.com/dlx-designlab/Attune/blob//master/Hardware/schematics/Stand_Plate.PDF)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/12.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/13.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/14.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/15.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/16.jpg)

* Scope Stand X-Bracket Holes Drilling + Tapping - see [this scematic](https://github.com/dlx-designlab/Attune/blob/master/Hardware/schematics/Stand_Base_Machining.PDF) and this [Tapping Tutorial](https://www.youtube.com/watch?v=r6Ijd9o-C10)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/17.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/18.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/19.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/20.jpg)

2. Plate Adaptor Assembly  
**Make sure square nuts are pushed in as far as possible, and that they are not at an angle**  
![plate assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/Plate_Adapter_Assembly.gif)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/21.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/22.jpg)

3. Pre-Attach X,Y,Z Axis Motors to Brackets  
*This is just an initial assembly - the screws shouldn't be fastened tightly. A precise calibration will be performed later  
![X motor assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/X_Motor_Assembly.gif)
![Y motor assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/Y_Motor_Assembly.gif)
![Z motor assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/Z_Motor_Assembly.gif)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/25.jpg)


4. Y-Bracket Assembly on Stand Base  
* The linear axis bars have a tight fit - they might require some jiggling to insert all the way.
* The central lead screw must be screwed in all the way. It might be a stuck in the beginning and the end - some pliers might be required.
* The set screws shouldn't be screwed in too tight. The torque required should be, more or less, half of the amount needed to unscrew the cap of water bottle.
![Y bracket assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/Y-bracket-Assembly.gif)

5. X-Bracket Assembly  
![X-Bracket assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/X_bracket_Assembly.gif)

6. Z-Bracket Assembly![Z-Bracket assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/Z_bracket_Assembly.gif)

7. Z-Axis Scope Holder Assembly
![Z-axis holder assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/Z-Axis_Scope_Holder_Assembly.gif)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/26.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/27.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/31.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/32.jpg)

8. Motors Fastening, Balancing and Manual Calibration  
![Coupling positioning](https://github.com/dlx-designlab/Attune/blob/master/img/Coupling_positioning_ON_MOTOR.jpg)  
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/29.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/30.gif)  
IMPORTNANT: Don't forget to fully fasten the 4 bolts on each motor after the calibration is done

9. Acrylic Frame to Metal Stand + Temp Sensor Attachment  
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/33.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/34.jpg)

10. X, Y Limit Switches Assembly
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/45_01.jpg)
![Step](https://github.com/dlx-designlab/Attune/blob/master/img/45_02.jpg)

11. Mount DC and audio sockets to Enclosure Bottom (add pictures)  

12. Mount Mechanics to Enclosure Bottom Frame (add pictures)  

13. Attach Enclosure Back To Enclosure Bottom (add animation)  

14. Mounting Raspberry Pi (add pics / animation)  

15. Wiring Pi to Assembly (add pics)  

16. Fixing Scope in the Z-Axis Holder (add pics)  

17. TOF Sensor Mounting (add pics)  

18. Finger Rest Plate Assembly (add pics / animation)  

19. Calibrating Motors - See the [[GRBL]] wiki page

20. Cable Management (add pics)  

21. Printing + Applying Labels (add pics)

### Enclosure Assembly
1. Glue Rail Guides to Acrylic Walls (add pics / animation)
2. Glue Front Rails together (add pics / animation)
3. Glue Front 2 front Acrylic Plates to rails (add pics / animation)
4. Glue Acrylic Walls to Base (add pics / animation)
5. Assemble Inner Drawer and Attach to back wall (add pics / animation)
6. Attach Top Cover (add pics / animation)
7. Slide in Front Rails (add pics / animation)
8. Insert Pins into side walls and front rails (add pics / animation)
![enclosure assembly animation](https://github.com/dlx-designlab/Attune/blob/master/img/enclosure-animation-full.gif )

## Calibration and QA
The machine default settings are stored in the `Attune/scope_control_app/scope_settings.json` file.  
Use this file to optimize the default machine settings. 

To calibrate and check the machine works as expected, test it with several users (10-20).
1. Remove the machine front cover to get better visibility of the microscope position and motions.
2. Turn on the machine and connect a control device (Laptop, Tablet or Phone).
3. For each user repeat the following steps on the pinky, ring, middle and index fingers on both hands:  
    1. create a new UUID (bottom left corner of the capture app)
    2. apply mineral oil to the finger and place it all the way in the finger rest
    3. make sure the finger is relaxed and not pressed against the finger-rest (to allow natural blood circulation in the finger)
    4. for better stability, make sure the user's elbow is resting on the table or on the chair arm-rest
    5. press the "find capillaries" button in the position control panel
    6. observe the process and **make notes of any fail-points**
    7. manually fine-tune the X,Y,Z, Focus position the to the middle of the nail-fold.
    8. check the distance of the microscope from the finger is within a few mm range
    9. if needed, adjust the image brightness and take note of the value 
    10. take note of the X,Y,Z values at the middle of the nail fold
    11. capture a single picture
    12. capture a panorama
    13. record video (only one video for one of the fingers is enough, there is no need to record a video for each finger)
4. After testing with several users adjust the default scope settings in the  `scope_settings.json` file based on the notes you took during the tests, and keep testing. Here are some guidelines to help you adjust the settings:
    * **"Absolute Focus"**: Higher value = the microscope needs to be closer to the finger. You need to find a good default value for the minimum possible distance from the user's finger (for better quality images - large capillaries) while preventing the microscope from touching the user's fingers.
    * If the **Find-Capillaries** cycle fails before even moving along the Y-axis you might need to decrease the value of the `Absolute Focus` property or the `scope_min_dist` property. Test those settings to make sure the microscope does not touch the user's finger at any point.
    * **"Brightness"** property should be as low as possible to decrease the noise in the image. You will have to increase it when setting lower `Absolute Focus` value or higher `scope_min_dist` values.
    * **"fnger_home_pos"**: The values of this property should be based on the average values you collected from the users during testing.  
        * **x_pos**: the average nail-fold center position 
        * **y_pos**: a good starting point for the automatic "find-capillaries" cycle. Slightly above the average oil-line where the nail texture is still well visible and not smoothed by the oil to allow an easy initial-focus.
        * **z-pos**: the initial height from which the TOF sensor measures the finger size. Preferably as far as possible (min value is 1)
        * If you find many users hit the Y-Axis-Limit check the Y-Axis motion range or consider re-adjusting the finger rest position
        * **panorama-size**: adjust those properties if the captured panoramas are too small or too big. Make sure the values do not exceed the X-axis motion limits.
5. Report any issues detected in the [issues section](https://github.com/dlx-designlab/Attune/issues) 
