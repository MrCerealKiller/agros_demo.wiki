# Working with the Intel Realsense D435i Camera
### Firmware Updates
Firmware updates are done using the intel-realsense-dfu tool. It's _currently_ not
released on Bionic, but you can safely use the Xenial main ppa to download the tool.

You can find new firmware updates [here](https://downloadcenter.intel.com/product/190004/Intel-RealSense-Depth-Camera-D435i)

To check the firmware version, use: `intel-realsense-dfu -p`

To upload a new firmware binary, use: `intel-realsense-dfu -b BUS_NUMBER -d DEVICE_NUMBER -f -i PATH/TO/SIGNED/BIN`

_Note: you can see the bus and device numbers using `lsusb`. The devices will be tagged as "Intel Corp."_

### Some Issues
These are some issues that have been encountered and how to resolve them.
* **"[ WARN]: Hardware Notification:USB SCP overflow,1.55895e+12,Error,Hardware Error"**: This is
a result of trying to pass too much information over the USB port. High resolutions and framerates or
using USB 2.0 may be the cause. If the resolution or framerate is required, consider disabling
streaming from sources you will not be observing. They will still be evaluated normally on-board. From
experience, this makes the system increasingly unstable and often requires a hard reset.