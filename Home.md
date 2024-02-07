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

## Installment
There are two ways of installing the system:
### Fresh Pico W
If you want to install the system on a Pico W with out the main.py, you need to upload all files from 'mainstay' and from the sensor of choice. Check afterward the IP addresses!
### Pico W with main.py
A Pico W with the main.py + pico_utils.py can use the remote programming made possible in extensive work in said file. Note, that both files are required to be on the Pico W and you need a stable internet connection. The python file to upload the content of a folder designated in the file is uploadtest.py. Please do not touch main.py and pico_utils.py if not necessary. Messing with these files will at some point in time break the remote programming.


