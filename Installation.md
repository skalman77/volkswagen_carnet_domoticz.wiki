# Installation Guide
Below you will find an instruction how to install and use VW CarNet script in Domoticz

## Prerequisite
For the script to work you must ensure that you have Python installed, together with required modules, on your domoticz server.

The following Modules are necessary:
* re
* requests
* json
* sys
* time
* pprint
* argparse

## Pull files from Github
1. SSH into your domoticz server
2. Run the following command from your home folder (probaly the folder you get to after SSH login). 

`git pull https://github.com/skalman77/volkswagen_carnet_domoticz.git`

## Copy Domoticz scripts
1. Run the following command to copy necessary scripts to Domoticz folder

`./copy_domotixz_script.sh`

## Create virtual devices in Domoticz
You need a number of different devices, in order to retreive VW CarNet status and be able to control charging, climate and windows heating.

You should create:
* 2 virtual sensors for battery level and electricity range (how far you will get on electricity)
* 3 virtual switches for charging, climat control and windows heating control

When devices are created, please lookup and document the IDX of each device. You will need it later on.

You find information about creating virtual hardware on Domoticz WiKi.

## Edit script
You will now need to change some variables in the scriped called `carnet_domoticz.py`.
1. Open file with a text editor (nano or vi).
2. Change the following variables to meet your setup. IDX is the number of your devices, which you looked up earlier.

* carnet_username ='Your username' # VW Car-net registered e-mail address
* carnet_password  = 'Your Password' # VW Car-net password
* DOMOTICZ_SERVER = '127.0.0.1' # IP/Hostname to Domoticz Server
* DOM_BATTERY_LEVEL_VALUE = 'IDX' # IDX of Device/Custom percentage sensor
* DOM_RANGE_VALUE = 'IDX' # IDX of Device/Custom Sensor
* DOM_CHARGE_SWITCH = 'IDX' # IDX of Device/Virtual Switch
* DOM_HEAT_SWITCH = 'IDX' # IDX of Device/Virtual Switch
* DOM_WINDOW_SWITCH = 'IDX' # IDX of Device/Virtual Switch

3. Save the script

## Create cron job
You will need a cron job, which will poll the VW CarNet server and retreive current values

1. Run the follogin command

`crontab -e`

2. Add the following text at the end of the file. You specify how often you would like the script to run by replacing 5 with the number of minutes you would like.

`*/5 * * * * ~/volkswagen_carnet_domoticz/carnet_domoticz.py -t info`

## Update virtual switches
The last step is to make your virtual switches to control the VW CarNet services. Edit each **virtual switch** thru domoticz web interface and add on/off script to each switch. You should add the scripts with the following format:

`script://VW_CarNet/"scriptname".sh`

The name of the scripts are:
* Charging on = carnet_charge_on.sh
* Charging off = carnet_charge_off.sh
* Climate on = carnet_climatisation_on.sh
* Climate off = carnet_climatisation_off.sh
* Windows heating on = carnet_windowsheat_on.sh
* Windows heating off = carnet_windowheat_off.sh