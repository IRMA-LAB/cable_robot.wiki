This page is mostly copy/paste from the [Installation](https://github.com/UNIBO-GRABLab/cable_robot/wiki/Installation) page but accounts for some variations necessary to compile a real-time Linux kernel under version 5.xx, and to run the EtherCAT Master under the same version. Please note that since RT features are required for this application, it is not recommended to run Linux on a virtual machine.

### Install Linux OS

1. Download _Ubuntu 20.04.1 LTS_ image from [here](http://releases.ubuntu.com/releases/focal/ubuntu-20.04.1-desktop-amd64.iso)
2. Create a bootable USB stick (for instance using [_Rufus_](https://rufus-usb.it.uptodown.com/windows) for Windows)
3. Install the operating system alongside Microsoft Windows (it is necessary because the majority of drive systems has to be set up in a Windows based environment)
4. Make sure to leave twice the RAM space as _swap area_ and to have only one additional partition as root `(/)`
5. Download all the necessary updates during installation (better having wired ethernet connection)