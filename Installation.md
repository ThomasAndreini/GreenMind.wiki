Grower Assistant was developed for the Raspberry pi platform, currently a Raspberry pi 2 is used to guarantee a low cost, but in the future new features will be implemented that may require a more powerful platform, so it makes sense to buy a Raspberry pi 3 or even better a pi 4 with 4 Gb of ram in order to be sure not to have problems with slowdowns or memory even in future releases.

You need these items:

* Raspberry pi 2 or higher
* Microsd 8GB or higher
* Power supply 5v usb based on the raspberry model
* Power supply 5v for relay 1 ampere is enough
* Relay for Raspberry pi like this

![](https://www.raspberryitalia.it/wp-content/uploads/2019/01/modulo-rel-a-1-canale-5-v-per-arduino-raspberry-pi-pic-avr-arm-mcu.jpg)


### Prepare micro SD
Download Raspberry pi OS light, you can donwload Raspberrypi imager [here](https://www.raspberrypi.com/software/), install Raspberrypi imager, plug your micro SD in your computer and open Raspberrypi imager.

![](https://assets.raspberrypi.com/static/md-bfd602be71b2c1099b91877aed3b41f0.png)

On operating system select Raspberry Pi OS (other) then Raspberry Pi OS Lite(32 bit), on storage select your micro sd card, finally make a click on write button.
After process is finished close Raspberry Pi imager, write an empty text file named "ssh" (no file extension) to the boot partition of the card. When it sees the "ssh" on its first boot-up, Raspberry Pi OS will automatically enable SSH (Secure Socket Shell), which will allow you to remotely access the Pi command line from your PC.

![](https://cdn.mos.cms.futurecdn.net/vszT3tgmZHkcyRibiQgDaW-970-80.jpg)

### Raspberry pi set
Remove your micro sd from computer and insert in Raspberry pi, plug ethernet cable and power plug.
Aftes few minutes (depend what Raspberry Pi model you use), you can connect via ssh, insert address "raspberrypi", user "pi" and password "raspberry", after log in remember to change password via passwd command!
Grower Assistan work strictly with time, so is more important to set your local time, change it with this command:
`sudo raspi-config`
Select Localisation Options then Timezone, select your country and your city, now exit with esc button.
Now it's time to update your Raspberry, write on terminal:

`sudo apt update`

`sudo apt upgrade -y`

 reboot Raspberry via command `sudo reboot now` 

Install node red with this script:

`bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`

Type y for install node red and node.js and type y again for install Rapberry Pi nodes, when installation is finish made node red run on startup:

`sudo systemctl enable nodered.service`

Now open and close Node Red:

`node-red-start`

Wait until Node Red is started, then press Ctrl + C to exit from Node Red console and type

`node-red-stop`

Create a folder in the home called GrowerAssistant:

`mkdir /home/pi/growerassistant`

and enter on it

`cd /home/pi/growerassistant`

download file project json

`wget https://raw.githubusercontent.com/ThomasAndreini/GrowerAssistant/master/growerassistant.json`

open settings.js configuration file of Node Red

`nano /home/pi/.node-red/settings.js`

search this line

`/** Context Storage
      * The following property can be used to enable context storage. The configuration
      * provided here will enable file-based context that flushes to disk every 30 seconds.
      * Refer to the documentation for further options: https://nodered.org/docs/api/context/
      */
     //contextStorage: {
     //    default: {
     //        module:"localfilesystem"
     //    },
     //},`

and remove slash comment, the text must be like this:

`/** Context Storage
      * The following property can be used to enable context storage. The configuration
      * provided here will enable file-based context that flushes to disk every 30 seconds.
      * Refer to the documentation for further options: https://nodered.org/docs/api/context/
      */
     contextStorage: {
         default: {
             module:"localfilesystem"
         },
     },`

go in upper page and find this:

`flowFile: 'flows.json',`

replace with this:

`flowFile: '/home/pi/growerassistant/growerassistant.json',`

now press Ctrl+O, Enter, Crtl+X, Enter to save and exit.

It's time to install extra nodes, go in to node red folder

`cd /home/pi/.node.red`

and type this for install extra nodes

`npm install node-red-dashboard`

`npm install node-red-node-sqlite`

`npm install node-red-contrib-ui-timelines-chart`

`npm install node-red-node-ui-table`

`npm install node-red-node-pi-gpio`

Don't worry about warn and go ahead, it's finally time to start Node Red:

`node-red-start`

Check if there are some error, if not you can exit to debug by press Ctrl + C, log in the webpage using your browser at index





