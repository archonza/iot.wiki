* Create a bash script with naming convension <app_name.sh>.<br/>
* Place the script in /iot/scripts.<br/>
* Copy the following code into the script:<br/>
`#!/bin/bash`<br/>
`# This script ensures environment variable is set before executing make for application helloworld.`<br/>
`if [[ -z "${FIRMWARE_MAIN}" ]]; then`<br/>
   `echo "Please configure FIRMWARE_MAIN environment variable!"`<br/>
`else`<br/>
   `cd $FIRMWARE_MAIN`<br/>
   `make PLATFORM=photon APP=helloworld`<br/>
`fi`<br/>
* Replace 'helloworld' with the name of you application.<br/>
* Add a user environment variable called 'FIRMWARE_MAIN'.<br/>
* Set FIRMWARE_MAIN environment variable to the sparkfun photon firmware main folder. (e.g. /c/sparkfun/fw/main)