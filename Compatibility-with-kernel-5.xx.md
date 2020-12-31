This page is mostly copy/paste from the [Installation](https://github.com/UNIBO-GRABLab/cable_robot/wiki/Installation) page but accounts for some variations necessary to compile a real-time Linux kernel under version 5.xx, and to run the EtherCAT Master under the same version. Please note that since RT features are required for this application, it is not recommended to run Linux on a virtual machine.

### Install Linux OS

1. Download _Ubuntu 20.04.1 LTS_ image from [here](http://releases.ubuntu.com/releases/focal/ubuntu-20.04.1-desktop-amd64.iso)
2. Create a bootable USB stick (for instance using [_Rufus_](https://rufus-usb.it.uptodown.com/windows) for Windows)
3. Install the operating system alongside Microsoft Windows (it is necessary because the majority of drive systems has to be set up in a Windows-based environment)
4. Make sure to leave twice the RAM space as _swap area_ and to have only one additional partition as root `(/)`
5. Download all the necessary updates during installation (better having wired ethernet connection)

Once Ubuntu is up and running, a real-time kernel must be installed.

### Install real-time kernel

Some kernel versions cannot be installed, if you are running ubuntu 20.xx. For example, with Ubuntu 20.04.1 LTS only _5.xx_ kernels can be used. One of the latest stable releases of the RT kernel is the _5.4.84_, which is employed here.
To obtain it, follow the instructions below:

1. Go [here](https://mirrors.edge.kernel.org/pub/linux/kernel/v5.x/) and download _linux-5.4.84.tar.xz_ (use `CTRL+F` to quickly spot it);
2. Go [here](https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/5.4/) and download _patch-5.4.84-rt47.patch.xz_ (it may be in `older/`);
3. Open a terminal and execute the following commands:

```bash
cd Downloads
tar xf linux-5.4.84.tar.xz
cd linux-5.4.84
xzcat ../patch-5.4.84-rt47.patch.xz | patch -p1
cp /boot/config-$(uname -r) .config
sudo apt install flex bison
yes "" | make oldconfig
sudo apt-get install libncurses-dev libssl-dev libelf-dev
make menuconfig
```

In the DOS-style window, you are prompted to, use the keyboard to navigate to `General setup` -> `Preemption Model` and select `Fully Preemptible Kernel (RT)`. Then save and exit.

Next, conclude the installation by compiling the kernel as follows (it will take some minutes):

```bash
make modules -j$(nproc)
make -j$(nproc)
sudo make modules_install
sudo make install
cd /lib/modules/5.4.84-rt47
sudo find . -name *.ko -exec strip --strip-unneeded {} +
sudo gedit /etc/initramfs-tools/initramfs.conf
```
at this stage, a document is opened (if you don't like gedit, please use any other text editor). You need to find the line `COMPRESS=lz4` and modify it with `COMPRESS=xz`. This is needed in order to shrink the huge initramfs image of RT kernel 5.xx, and consequently to avoid kernel panic at boot (many, many, MANY thanks to Aiden Yeomin Nam comment [here](https://stackoverflow.com/questions/51669724/install-rt-linux-patch-for-ubuntu/59678390#59678390)).

Then you can finish your installation with: 

```bash
sudo update-initramfs -u
sudo update-grub
```

Now you should be able to boot with the newly installed real-time kernel by using the advanced option in the grub at start-up. As far as the user is concerned, some minor lagging in the monitor might be experienced but it is normal. To test the kernel
and getting an idea of how a real-time application is set up, https://wiki.linuxfoundation.org/realtime/start can be consulted.