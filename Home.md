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

