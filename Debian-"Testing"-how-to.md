### Installation steps
1. Download the full DVD ISO (3.7 GB) from [here](http://cdimage.debian.org/cdimage/weekly-builds/amd64/iso-dvd/debian-testing-amd64-DVD-1.iso)
2. Download the non-free firmware (e.g. Intel WLAN drivers) from [here](http://cdimage.debian.org/cdimage/unofficial/non-free/firmware/testing/20161106/firmware.zip)
3. Unzip the firmware on to a USB stick, in a directory named "firmware". More about this [here](https://wiki.debian.org/Firmware)
4. Plug-in both USB sticks (or any other media) and boot the machine
5. Follow the [installation process](https://www.debian.org/releases/stable/amd64/ch06.html.en)

### Optional
After first boot, replace /etc/apt/sources.list with the following: [sources.list.zip](https://github.com/SKA-ScienceDataProcessor/FastImaging/files/578985/sources.list.zip)

### Notes
* Using the netinst ISO is discouraged as it may lack needed drivers for the hardware.
* It's possible to create a custom installer following [these](https://wiki.debian.org/DebianCustomCD) instructions.
* To be able to use sudo, be sure not to provide a root password during the installation. That way the root account will be disabled.

### Packages to install
* build-essential
* cmake
* git
* cppcheck
* valgrind
* libarmadillo-dev
* libspdlog-dev
* libtclap-dev