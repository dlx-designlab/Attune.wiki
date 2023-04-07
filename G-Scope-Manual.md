# Manual
Each G-scope should have a small booklet included in the box, describing the functionality of each button on the G-Scope. Get familiar with the manual as some buttons have multiple functionalities which might come in handy when working with the scope.  

[Genie Tech Software Download Page](http://genie-tech.co.kr/document/english/Technical/board_datasheet.php)

# Updating Firmware
**IMPORTANT:** Make sure the firmware version is matching with the G-Scope version, see the last page in the firmware update manual below.
1. Download the [Firmware Uploader and Drivers](https://drive.google.com/open?id=1YQM_qMEyGqQvfJqzLtM6RqQVSBEU1Ua9)
3. Download [the latest firmware](https://drive.google.com/drive/u/0/folders/1rbuHPXCD_8iMz7jaTIC8zG0RAdadoAn5)
2. Follow [this manual](https://drive.google.com/open?id=12-oNxyQDORUEEqDXW5UGW7Cqoicm1LJv) to install the driver and update the firmware


# Scale Calibration
Some G-Scopes scale calibration might be 1-10% off.  
Firmware 1.5.5 and above allows re-calibrating the g-scope for focus values range 80-140.  
A valid step value is an integer between 5 and 20.  
Please use the [latest AMCAP app](https://drive.google.com/file/d/13cf0XXGNh9nLZDgVwB2bH5wdWP4z5bZR/view?usp=share_link).  
Use a microscope calibration slide such as [this](https://www.amazon.co.jp/gp/product/B084V6VV4T/).  
More details soon...

# Pixel Dimensions (PD) Settings
* The capture app saves the image scale information in the captured images metadata.  
* For the scale information to be correct, you must set the `Intercept` and `Slope` values of the `PD_Calc` property inside the capture app [scope_settings.json](https://github.com/dlx-designlab/Attune/blob/scope_pi_app/scope_control_app/scope_settings.json) file after calibrating the G-Scope scale as **each G-Scope has different values**.  
* To calculate the `Intercept` and `Slope` values use [this script](https://github.com/dlx-designlab/Attune/tree/master/Experiments/YurisTests/focus_to_pd_converter) and [this spreadsheet](https://docs.google.com/spreadsheets/d/1KoPPZKwoJv3M23zj6LYY6TtypbhD7jQS7aq2TfIKBik/edit#gid=406418367) to save and verify your calculations.
* The script requires:
    * About 70 images for the entire focus range (140~70). 
    * Each image needs to be perfectly focused
    * The images should be placed in a folder named `gscope##`



