Experimental web UI is written using NodeJS. Work in progress. 

The aim of this component is to control the robocar from any device with a browser.

The user connects to the robocar's rasbperry via WIFI, accesses a certain endpoint and is able to launch AI-based driver or rosbag recording.


## Sketch of installation instructions:
* Download NodeJS from the [official website](https://nodejs.org/en/download/). Use "Linux Binaries (ARM) for ARMv7" version if you have Raspberry Pi 3 on your robocar.

    Here is the direct link (may be outdated):
[https://nodejs.org/dist/v12.13.1/node-v12.13.1-linux-armv7l.tar.xz](https://nodejs.org/dist/v12.13.1/node-v12.13.1-linux-armv7l.tar.xz)

* Unpack the archive to your python environment you use for the robocar. Make sure each directory is extracted to the corresponding target directory (e.g. bin -> bin, lib -> lib etc.)  


* Activate the the virtual environment.

* run something like `node index.js`

* connect your target device to the RPi via Wifi 

* access the port on RPi (http://YOUR_PI_ADDRESS:3000/)

* use the UI
