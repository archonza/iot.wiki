* Create a bash script with naming convension <app_name.sh>.
* Place the script in /iot/scripts.
* Copy the following code into the script:
`#!/bin/bash`
`# This script ensures environment variable is set before executing make for application helloworld.`
`if [[ -z "${FIRMWARE_MAIN}" ]]; then`
   `echo "Please configure FIRMWARE_MAIN environment variable!"`
`else`
   `cd $FIRMWARE_MAIN`
   `make PLATFORM=photon APP=helloworld`
`fi`
* Replace 'helloworld' with the name of you application.
* Add a user environment variable called 'FIRMWARE_MAIN'.
* Set FIRMWARE_MAIN environment variable to the sparkfun photon firmware main folder. (e.g. /c/sparkfun/fw/main)