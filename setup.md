# Electrical testing installation instructions

TODO:

- Order of operations
- Deprecate swinterlock?
- Create backup of ```rules.d```
- Create backup of configs + interlock bitfiles
- ```$VAR``` should be replaced by the relevant value of the variable, e.g. ```$USER``` should be manually replaced by ```jpatel``` or ```opmd```. 
- Install labremote. 

## Requirements and folder structure

- *nix OS
- Python 3.7+, 3.9 recommended.
- ```mkdir ~/Module_QC```, should install things inside this directory 

## Yarr

Documentation [here](https://yarr.web.cern.ch/yarr/)

```bash
git clone https://gitlab.cern.ch/Yarr/Yarr.git
cd Yarr
mkdir build
cd build
cmake3 ../
make –j4
make install
```

Notes:

```cmake3``` may need to be installed, provided by cmake

```make -j4``` takes ~10 mins 

### Vivado

Download .bin file [here](https://www.xilinx.com/support/download.html)
```
chmod a+x $FILENAME.bin
./$FILENAME.bin
```
This will provide an installer, run as any other program, be warned that it will take up about 80Gb!

### JTAG cable drivers

Documentation [here](https://www.george-smart.co.uk/fpga/xilinx_jtag_linux/)

```
mkdir ~/Xilinx
```

Find the [XLINIX download](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/archive-ise.html), scroll down to ISE Archive -> ISE Design Suite 14.7

```Xilinx_ISE_DS_Lin_14.7_1015_1.tar``` [16.5 GB]

Once you have the file, go into the downloaded directory
```
tar -xvf $XLINIXDIR
cd $XLINIXDIR
sudo chmod a+x ./xsetup
sudo ./xsetup
```

Error message: ```error while loading shared libraries: libncurses.so.5: cannot open shared object file: No such file or directory```

If ```ldconfig -p | grep ncurses``` returns ```libncurses.so.6```, do
```sudo ln -s /lib64/libncurses.so.{6,5}``` 

The installation should work now but remember that afterwards you should
```sudo rm /lib64/libncurses.so.5```

- Select Lab Tools
- Check Aquire/Manage a License Key.
- Uncheck Install cable drivers (does not work, use the method outlined below) – Saves you having to okay the dialog when it eventually fails! (see image below)
- Check Enable WebTalk (stops it complaining if you use WebPACK).
- Install into directory ```~/Xilinx```

Do not follow the rest of the documentation.


### Cable drivers

```
cd $VIVADO_INSTALLATION/2024.2/data/xicom/cable_drivers/lin64/install_script/install_drivers
./install_drivers
```

### Kernel drivers

Documentation [here](https://yarr.web.cern.ch/yarr/kernel_driver/)
```
git clone <https://gitlab.cern.ch/YARR/yarr-pcie/spec-driver.git>
cd spec-driver
cd src
make
sudo make install
sudo depmod
sudo modprobe -v specDriver
```

localDB setup:

```./localdb/setup_db.sh```

## Yarr flash firmware

Documentation [here](https://yarr.web.cern.ch/yarr/fw_guide/)

```
source /opt/Xilinx/Vivado/2019.2/settings64.sh
wget --backups=1 http://yarr.web.cern.ch/yarr/firmware/flash.sh
chmod a+x flash.sh
./flash.sh
```
Answer the questions as: 
- tef1001_R1 (if in doubt, it’s written on the underside of the card) 
- 1280Mbps 
- 16x1

If you get issues like «No devices detected» check the red box. A yellow light means on but the ribbon cable is not well connected; green means everything is well connected. Opening Vivado gives you confirmation of what is connected

Once this is done, reboot pc

To test functionality run ```lspci```, you should see Xilinix in the list
```
cd Yarr
bin/specComTest
```

If there are any issues run Vivado Device Manager to connect everything (make like Gatsby and check for the green light)

## Database tools
Documentation [here](https://gitlab.cern.ch/atlas-itk/pixel/module/module-qc-database-tools/-/tree/v2.2.9?ref_type=tags)

Prepare environment:
```
python3 –m venv py3_venv
source py3_venv/bin/activate
```

Set up access variables:
In ~/.bashrc set up the following variables:
```
export ITKDB_ACCESS_CODE1="$YOUR_ACCESS_CODE1"
export ITKDB_ACCESS_CODE2="$YOUR_ACCESS_CODE2"
```

Installation (ensure you are in the virtual environment):
```
git clone https://gitlab.cern.ch/atlas-itk/pixel/module/module-qc-database-tools.git
cd module-qc-database-tools
python –m pip install .
```

## Measurement tools

Documentation [here](https://gitlab.cern.ch/atlas-itk/pixel/module/module-qc-tools/-/tree/v2.1.1?ref_type=tags)

Installation:
```
git clone https://gitlab.cern.ch/atlas-itk/pixel/module/module-qc-tools.git
cd module-qc-tools
python –m pip install .
```

Install Labremote:
```
cd ~/Module_QC
git clone –recursive https://gitlab.cen.ch/berkeley/labRemote.git
cd labRemote
mkdir build
cd build
cmake3 ..
make
```

Note: correct to ```git clone https://gitlab.cern.ch/berkeleylab/labRemote.git --recurse-submodules -j8```. j8 flag imports submodules in parallel. This requires ```git --version``` >=2.13 

Copy ```ox1-input-hw.json``` into ```labRemote/src/configs```

```json title="ox1-input-hw.json"
{
    "version": "1.0",
    "options" : {
    },
    "datastreams": [
        {
            "name": "PowerSupplies",
            "sinks": ["Console", "db"]
        },
        {
            "name": "Climate",
            "sinks": ["Console"]
        }
    ],
    "devices": [
        {
            "name": "PS",
            "hw-type": "PS",
            "hw-model": "RS_HMP4040",
            "communication": {
                "protocol": "GPIBSerialCom",
                "port": "/dev/ttyACM1",
                "gpib_addr": 20
            }
        },
        {
            "name": "Peltier",
            "hw-type": "PS",
            "hw-model": "RS_HMP4040",
            "communication": {
                "protocol": "GPIBSerialCom",
                "port": "/dev/ttyACM2",
                "gpib_addr": 20
            }
        },
        {
            "name": "myVmuxMeter",
            "hw-type": "Meter",
            "hw-model": "DMM6500",
            "communication": {
                "protocol": "CharDeviceCom",
                "port": "/dev/ttyKeithley6500a"
            }
        },
        {
            "name": "HV",
            "hw-type": "PS",
            "hw-model": "Keithley24XX",
            "communication": {
                "protocol": "TextSerialCom",
                "port": "/dev/ttyUSB0",
                "baudrate": "B9600",
                "parityBit": false,
                "flowControl": false,
                "charsize": "CS8",
                "twoStopBits": false,
                "termination": "\n",
                "returnTermination": "\n"
            }
        }
    ],
    "channels": [
        {
            "name": "low-voltage",
            "hw-type" : "PS",
            "device": "PS",
            "channel" : 1,
            "program": {
                "maxvoltage": 5
            }
        },
        { 
            "name": "peltier",
            "hw-type" : "PS",
            "device": "Peltier",
            "channel" : 2
        },
        {
            "name": "Multimeter A",
            "hw-type" : "PS",       
            "device": "myVmuxMeter",
            "channel" : 1
        }
    ]
}
```


## Analysis tools

Documentation [here](https://gitlab.cern.ch/atlas-itk/pixel/module/module-qc-analysis-tools/-/tree/v2.1.1?ref_type=tags)

Installation:
```
git clone https://gitlab.cern.ch/atlas-itk/pixel/module/module-qc-analysis-tools.git
cd module-qc-analysis-tools
python –m pip install .
```

## localDB

**ONLY USE DOCKER INSTALLATION, DIRECT IS NOT COMPATIBLE WITH ALMA9**

### Install docker:

Documentation [here](https://docs.docker.com/engine/install/rhel/#install-using-the-repository)


Install docker:
```
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

This last instruction may change, double check the docs

Fingerprint: 060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35

Run ```getent groups``` to verify that the ```docker``` group has been made

Add the current user to the group:
```
sudo usermod -aG docker $USER
```
Restart the PC and then run ```groups``` to verify that the user has been successfully added.

```
sudo systemctl enable --now docker
```

```your.host.com``` is, e.g. ```pplxdaq26.nat.physics.ox.ac.uk``` (replace the first with your computer name)



Set up mongodb:

```
docker network create web
docker run -d --rm -p 27017:27017 -v ${PWD}/data/mongodb:/data/db --name mongodb --net web mongo:latest
```
Instructions above have been swapped around, now correct.

Or instead of latest put the stable one in Mattermost (also in the yml file)

```
docker run -d --rm -p 8080:5000 \
           --name localdb --net web \
           gitlab-registry.cern.ch/yarr/localdb-tools/viewer:v2.6.8-rc0 \
            --host=mongodb \
            --port=27017 \
            --db=localdb \
            --username=${LOCALDB_USERNAME} \
            --password=${LOCALDB_PASSWORD} \
            --userdb=localdbtools \
            --fhost=0.0.0.0 \
            --fport=5000
```

Maybe create a ```setup.sh``` in case of crashes:
```
docker network create web
docker run -d --rm -p 27017:27017 -v ${PWD}/data/mongodb:/data/db --name mongodb --net web mongo:latest
```
### Install the localDB

Documentation [here](https://atlas-itk-pixel-localdb.docs.cern.ch/install.html)

Use the Docker Compose (with Traefik) installation method

For the above, 
```
mkdir –p data/mongodb
python create_admin.py admin password
```

Problematic data transfer fix:
Create in localdb data/mongodb, copy create_admin.sh into it and remove the first couple of lines which cause an error (create_admin.sh is in localdb-tools/setting)
Then do: docker exec –it mongodb bash
Then run create_admin.sh in the page that appears


### MongoDB fix:

In docker-compose

Remove entrypoints.mongoDB.address

In ports comment out 27017

In mongodb comment out the labels and have ports 27017
```
export LOCALDB_USERNAME=admin
export LOCALDB_PASSWORD=password
docker compose down
docker compose up -d
```

To update:

```docker compose down```

Modify localdb version in docker-compose.yml file

```docker compose up -d```

## Hardware interlock

Obtain necessary files:

```git clone https://gitlab.cern.ch/sfkoch/itk-dcs-interlock.git```

You can find Configuration.json in interlock_GUI, open it and look go the bitfile. 

Copy over the bitfile from

```json title="Configuration.json"

```

Copy the bitfile over into your working directory so it can be found

The file also contains the RIO address

Get instrument naming rules:

In ```/etc/udev/rules.d``` copy over the rules for address memories.

touch and add to 99-usb-serial.rules:
```
# HMP4040 OPMD Ox. ID: 81637
SUBSYSTEM=="tty", ATTRS{idVendor}=="0aad", ATTRS{idProduct}=="0117", ATTRS{serial}=="VCP104122", SYMLINK+="ttyHMP4040a"
# HMP4040 OPMD Ox. ID: 81638
SUBSYSTEM=="tty", ATTRS{idVendor}=="0aad", ATTRS{idProduct}=="0117", ATTRS{serial}=="VCP100416", SYMLINK+="ttyHMP4040b"
# Keithely2410 via neon blue and silver adapter cable, ID: 
# 1a86:7523
SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", SYMLINK+="ttyKeithley2410a"
#Wiener EHS 84 010 n, Ox ID: 111930
SUBSYSTEM=="tty", ATTRS{idVendor}=="067b", ATTRS{idProduct}=="23a3", SYMLINK+="ttyWienerEHS84"

```

same for 99-usbtmc.rukes:
```
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="1ab1", ATTRS{idProduct}=="0c94", GROUP:="usbtmc", MODE:="0666"
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="05e6", ATTRS{idProduct}=="6500", GROUP:="usbtmc", MODE:="0666"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="1ab1", MODE:="0666"

# Rigol DM3068 Ox ID: 79827
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="1ab1", ATTRS{idProduct}=="0c94", ATTRS{serial}=="DM3O200100005", SYMLINK+="ttyRigolDM3068a"

# Keithley 6500 DMM Ox ID: 105391
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="05e6", ATTRS{idProduct}=="6500", ATTRS{serial}=="04626841", SYMLINK+="ttyKeithley6500a"

# Chiller Ox ID: xxxx
SUBSYSTEMS=="usb", ACTION=="add", ATTRS{idVendor}=="2675". ATTRS{idProduct}=="0002", SYMLINK+="ttyChiller"
```

Where the idVendor and the idProduct can be found using the lsusb -v and displayed as ID idVendor:idProduct 



Remove the xlinix rules so they don’t interfere with a later xlinix installation


### Prepare crate for first launch:

ssh into the address

```
nirtcfg –set section=eth0, token=dhcpenabled, value=1
nirtcfg –set section=eth0, token=$IP_ADDRESS, value=$$$
```


Where ```$$$``` is what you get on the target pc when typing ```ping ppopmdio03```

Set up Nifpga by downloading the crio drivers of 2024 Q4 (or latest as applicable)

Then install ni-rio

And ni-fpga-interface




## Icicle

Documentation [here](https://gitlab.cern.ch/icicle/icicle)

Installation:
```
git clone https://gitlab.cern.ch/icicle/icicle.git
cd icicle
python -m pip install .
```

```sudo usermod -aG dialout $USER```

(to connect opmd with the USBs) (log out and in)


## Tricicle

Documentation [here](https://gitlab.cern.ch/icicle/tricicle)

Installation:
```
git clone https://gitlab.cern.ch/icicle/tricicle.git
cd tricicle
pip install -e “.[qt5]”
```

## SWInterlock

Documentation [here](https://gitlab.cern.ch/umolinat/atlas-testing-swinterlock)

Installation:
```
git clone https://gitlab.cern.ch/umolinat/atlas-testing-swinterlock.git
```

## TC_SWInterlock

Documentation [here](https://gitlab.cern.ch/umolinat/atlas-testing-tcswinterlock)

Installation:
```
git clone https://gitlab.cern.ch/umolinat/atlas-testing-tcswinterlock.git
```

Fixes:
Go to icicle in pidcontroller-bugfix branch

Install xterm:
```
yum provides “*bin/xterm”
yum install xterm
```

## Grafana server

You can find the grafana server at 
pplxatlasitk01.nat.physics.ox.ac.uk:3000

User: labstatus \
Pwd: physics@oxford

User: admin \
Pwd: itkoxford
