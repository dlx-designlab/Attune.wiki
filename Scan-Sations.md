# Manual Scan Station
* [Bill of Required Materials (BOM)](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=1395617692)
* [Raspberry Pi Setup Guide](https://github.com/dlx-designlab/Attune/wiki/Raspberry-Pi-Guide)
* [CAD Files](https://network80.autodesk360.com/g/projects/20200608305808376/data/dXJuOmFkc2sud2lwcHJvZDpmcy5mb2xkZXI6Y28uQU01N01Bd2RSMUNKeUE5akZLbDkxZw) (Fusion 360 Project)
* [User Manual Video](https://drive.google.com/open?id=1UGosltpiTTRVk1M68v4wk4j1CBHPzUI-)
* [User Manual and Protocol](https://drive.google.com/open?id=1hRV6o16Y17pR-OBHOM5mkdMGKWqtVYQa)


# Robotic Scan Station (Roboscope)
* [Bill of Required Materials (BOM)](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=661046889)
* [Asembly Breakdown](https://docs.google.com/spreadsheets/d/1G9k--4rpwO_sfalWalQUl0dGAQbnW6kOHTL1eSdhoC4/edit#gid=1798248355)
* [Raspberry Pi Setup Guide](https://github.com/dlx-designlab/Attune/wiki/Raspberry-Pi-Guide)
* [CAD Files](https://network80.autodesk360.com/g/projects/20200608305808376/data/dXJuOmFkc2sud2lwcHJvZDpmcy5mb2xkZXI6Y28uQU01N01Bd2RSMUNKeUE5akZLbDkxZw) (Fusion 360 Project)


## Assembly Manual:
### Pre-Assembly Fabrication
1. 3D Printing and Laser Cutting:
- 3d print all PLA parts
- aser-cut all acrylic parts
- Sand and drill 3D printed parts 
- Placing Inserts

2. Scope Stand
- Dissaembling Scope Stand
- Scope Stand Base Plate Drilling
- Scope Stand Bottom Hole Milling
- Scope Stand X-Bracket Holes Drilling + Tapping

3. Soldering
* Solder X, Y Motor cables extensions
* Solder DC Splitter
* Solder USB Breakout to Stepdown Converter
* Solder Stepdown Input cable
* Solder Pi Shield DC Power cable
* Solder sensors to Grove cables
* [Flip the SDA and SCL pins of the grove connector on the Pi-GRBL-CNC shield](https://forum.protoneer.co.nz/viewtopic.php?f=22&t=7656)
* Solder DC input cable and connector to the splitter
* Solder Audio Jack and Socket
* Solder 5V Connector to PI CNC Shield
* Connect Cables to Green Connectors

4. Software
- Pi Software Installation
- Scope Firmware Update
- Pi and Electronics Assembly
- Scope Tip Diffuser Assembly
- TOF Sensor Holder Attachment

### Mechanical Assembly
1. Plate Adaptor Assembly  
A few words and comments about this step go here.  
Things to pay extra attention to, [links to files](https://github.com/dlx-designlab/Attune/blob/Hardware/cad_files/plate.dxf) and anything else to makes this step clear.  
We can also make some important notes in **BOLD** or _italic_  
![plate assembly animation](https://github.com/dlx-designlab/Attune/blob/Hardware/img/assembly_anim_01.gif)
2. Pre-Attach Motors to Brackets
3. Y-Bracket Assembly on Stand Base
4. X-Bracket Assembly
5. Z-Bracket Assembly
6. Z-Axis Scope Holder Assembly
7. Acrylic Frame to Metal Stand + Temp Sensor Attachment
8. X, Y Limit Switches Assembly
9. Mount DC and audio sockets to Enclosure Bottom
10. Mount Machanics to Enclosure Bottom Frame
11. Motors Fatening, Balancing and Manual Callibration
12. Attach Enclosure Back To Enclosure Bottom
13. Mounting Raspberry Pi
14. Wiring Pi to Assembly
15. Fixing Scope in the Z-Axis Holder
16. TOF Sensor Mounting
17. Finger Rest Plate Assembly
18. Calibrating Motors
19. Cable Managment
20. Printing + Applying Labels

### Enclosure Assembly
1. Glue Rail Guides to Acrylic Walls
2. Glue Front Rails together
3. Glue Front 2 front Acrylic Plates to rails
4. Glue Acrylic Walls to Base
5. Assemble Inner Drawer and Attach to back wall
6. Attach Top Cover
7. Slide in Front Rails
8. Intest Pins into silde walls and front rails