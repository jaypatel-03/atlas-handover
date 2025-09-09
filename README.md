## TODO

- Generate new API tokens to put in the interlock code (main.py) and thermal cycle logging. 
- Add Wiener crate to local network so that both PCs can access. Remember to use the new IP address
- Finish setting up DAQ27 PC and installing software (logs for these and what I've done are in setup.log):
    - Try reinstall labRemote (may have changed git repo) 
    - Finish installing the Docker
    - Install hardware interlock (git commit and push changes made by Simon on DAQ26 first [he added the SCPI functionality])
    - Install cable drivers for Xilinx
    - Install kernel drivers
    - Flash YARR firmware
    - Add Xilinx and Vivado licences if needed
- Buy 16/0.2 wire reels for wiring up the 2x 37-pin d sub connectors for Wiener LV. Wiring diagram can be found on pg 7 of MPOD manual (https://www.jlab.org/Hall-B/svt/documents/manuals/MPOD.pdf). TBD which channels actually need to be wired up.
- Order and wire up 8 BNC -> SHV cables for HV outputs
- Add moving average around bottom loop in LabView project
- How to get to constant current mode from the Wiener crate?
- Update Electric Testing Setup PowerPoint/use the setup.md file instead.  

## To free up space on disk:
- Delete files from Module_QC/Yarr/data
- ```yum autoremove``` to clean old packages
- ```docker image ls``` to view images then ```docker image prune -a``` to remove old docker images (read through https://docs.docker.com/reference/cli/docker/image/prune/).

## To change default values for the interlock GUI:
/itkinterlockdcs/MainWindowQt5.py\
Ctrl + F: mod<n>_<line> where n is the module you want to change\
Lines: \
- 1 - 4: Pt100
- 5 - 8: NTC
- 9: Humidity
- 10: Air temp
- 11: Air pressure
- 12 Vacuum pressure
- 13: Lid switch


SSH key passwords in the back of my logbook if you really need my SSH key. Else, make another one. 

## To generate LabView bitfile: 
Open the project with 32-bit LabView \  
Open the InterlockControl.lvproj file \
Navigate to NI-cRIO/FPGA Target/Build Specifications -> Right click/New/Compilation \
For the source files, select only the top-level project and this will load in all dependencies.\
This will take around 10-20 minutes.

## To edit sudo pemissions without visudo:
Edit /etc/group \
Add username to wheel group 
Logout and log back in 

## Where stuff is
Some stuff is in the Really Useful Box in the gowning room labelled "ATLAS (Jay)":
- Cables + banana connectors ordered from RS for Wiener crate
- Spare Peltier 
