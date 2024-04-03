# Slow Control Wiki for SHiP SBT Testbeam campaign 2023 - 2024 

This repository contains software from teh SHiP SBT Testbeam Campinas. It includes the Software for the Pico W driven sensors, not Doberman (differnet repository). The software is property of Tim Molzberger and the AG Schuman, for contact please contact me.  

## Overview
The content is structured like this:
* **Legacy** contains legacy software, which was used in 2023 or during earlier development stages.
* **Mainstay** is a reference to the 'A-50 Mainstay'. It contains the two primary python files which all sensors need and share.
* **Laser** contains the software for the Laserrangefinder and the class object.
* **Tilt** has all the software for the Tilt Sensor.
* **Env** is short for "environment", meaning environment sensor.
* **Press** features the single file necessary to read out the scintillator pressure sensor.
* **SIPM_Power** is the collection of files to run the SIPM Power control for the A7585D and to configure the EMUSIC board. Please note, that this software does not require the ATMega chip on the older EMUSIC boards but can communicate directly to the EMUSIC chip.
* **Dev** contains NOT files for the Pico W, but python files for debugging the system for development.

## Install
There are two ways of installing the system:
### Fresh Pico W
If you want to install the system on a Pico W with out the main.py, you need to upload all files from 'mainstay' and from the sensor of choice. You copy all files from these folders into the root of the Pico W. Do not save tehm in folders of any kind. Just copy+paste them directly onto your Pico W. Check afterward the IP addresses!
### Pico W with main.py
A Pico W with the main.py + pico_utils.py can use the remote programming made possible in extensive work in said file. Note, that both files are required to be on the Pico W. For using the extensive WiFi capabilities, one must ensure a stable WiFi which includes the Pico W and your device. This network does not require an internet connection (this is even suggested). The Python file to upload the content of a folder designated in the file is uploadtest.py. Please do not touch main.py and pico_utils.py if not necessary. Messing with these files will at some point in time break the remote programming.


# IPs
* Glowworms / SIPM Power #1-#8: 10.42.0.125 - 10.42.0.132
* Spider: 10.42.0.140
* Dragonfly / Tilt Sensor: 10.42.0.141
* Laser 1 Horizontal: 10.42.0.142
* Laser 2 Vertical: 10.42.0.143
* Env / Environment: 10.42.0.144
* Beetle / Scintillator Pressure Sensor: 10.42.0.145

`ips_cern = {`
    `"gw1" : (125,"GET_VOUT"),`
    `"gw2" : (126,"GET_VOUT"),`
    `"gw3" : (127,"GET_VOUT"),`
    `"gw4" : (128,"GET_VOUT"),`
    `"gw5" : (129,"GET_VOUT"),`
    `"gw6" : (130,"GET_VOUT"),`
    `"gw7" : (131,"GET_VOUT"),`
    `"gw8" : (132,"GET_VOUT"),`
    `"spider" : (140,"GET_HDIST"),`
    `"dragonfly" : (141,"GET_ANGLE"),`
    `"laser1" : (142,"GET_DIST"),`
    `"laser2" : (143,"GET_DIST"),`
    `"env" : (144,"GET_TEMP"),`
    `"beetle" : (145,"GET_PRES")`
`}`

# Misc for Test beam
How do you create software that runs on startup of a computer? (Ubuntu):
> Look into Dev!

# Access from outside

1. Fetch your lxplus username and password
2. Open a terminal. Use: `ssh -L 1492:194.12.159.165:1492 your_username@lxplus.cern.ch` 
3. Open a new window with Ctrl+Shift+T ans use: `ssh -L 3000:194.12.159.165:3000 your_username@lxplus.cern.ch`
4. Access the slow control by: localhost:1492

If you whish to download the data form the slow control:
1. Fetch your lxplus username and password
2. Open a terminal. Use: `ssh -L 8086:194.12.159.165:8086 your_username@lxplus.cern.ch` 
3. Download this [file](https://github.com/molztim/SHIP_SC_Picos/blob/main/influxdb/influxdownload.py).
4. Use the file while keeping the terminal alive.


