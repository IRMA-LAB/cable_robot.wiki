This page is mostly copy/paste from the [Installation](https://github.com/UNIBO-GRABLab/cable_robot/wiki/Installation) page but accounts for some variations necessary to compile a real-time Linux kernel under version 5.xx, and to run the EtherCAT Master under the same version. Please note that since RT features are required for this application, it is not recommended to run Linux on a virtual machine.

### Install Linux OS

1. Download _Ubuntu 20.04.1 LTS_ image from [here](http://old-releases.ubuntu.com/releases/20.04.1/ubuntu-20.04.1-desktop-amd64.iso)
2. Create a bootable USB stick (for instance using [_Rufus_](https://rufus-usb.it.uptodown.com/windows) for Windows)
3. Install the operating system alongside Microsoft Windows (it is necessary because the majority of drive systems has to be set up in a Windows-based environment)
4. Download all the necessary updates during installation (better having wired ethernet connection)

Once Ubuntu is up and running, a real-time kernel must be installed.

### Install real-time kernel

Some kernel versions cannot be installed, if you are running ubuntu 20.xx. For example, with Ubuntu 20.04.1 LTS only _5.xx_ kernels can be used. One of the latest stable releases of the RT kernel is the _5.10.120_, which is employed here.
To obtain it, follow the instructions below:

1. Download _linux-5.10.120.tar.xz_ [here](https://mirrors.edge.kernel.org/pub/linux/kernel/v5.x/linux-5.10.120.tar.xz);
2. Download the real-time patch _patch-5.10.120-rt70.patch.xz_ [here](https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/5.10/patch-5.10.120-rt70.patch.xz) and download _patch-5.4.84-rt47.patch.xz_ (it may be in [older](https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/5.10/older/) folder);
3. Open a terminal and execute the following commands:

```bash
cd Downloads
tar xf linux-5.10.120.tar.xz
cd linux-5.10.120
xzcat ../patch-5.10.120-rt70.patch.xz | patch -p1
cp /boot/config-$(uname -r) .config
sudo apt install flex bison
sudo apt-get install libncurses-dev libssl-dev libelf-dev
yes "" | make oldconfig
make menuconfig
```

In the DOS-style window, you are prompted to, use the keyboard to navigate to `General setup` -> `Preemption Model` and select `Fully Preemptible Kernel (RT)`. Then save and exit.

Next, conclude the installation by compiling the kernel as follows (it will take some minutes):

```bash
make modules -j$(nproc)
make -j$(nproc)
sudo make modules_install
sudo make install
cd /lib/modules/5.10.120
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

### Install EtherCAT Master

To set up an EtherCAT Master application, please open a terminal and follow the instructions below. Depending on your target system, you'll need to clone a different branch of the etherlab repository. As a rule of thumb, if you are using a desktop PC with an Intel processor, you should have an Intel network card available, whereas if you are using a modern laptop, Realtek network cards are more common. Anyway, open a terminal to find out
```bash
sudo lshw -class network
```
and see if your network interface is using e1000e or r8169 driver. In the first case, you need to clone [this](https://gitlab.com/etherlab.org/ethercat/-/archive/e1000e-5.10/ethercat-e1000e-5.10.zip) repository, otherwise [this](https://gitlab.com/etherlab.org/ethercat/-/archive/realtek-5.10/ethercat-realtek-5.10.zip) one.


Unzip it, and enter the directory. Locally open a terminal and type:
```bash
apt-get install dh-autoreconf
./bootstrap
```
and depending on your network driver
```bash
./configure --disable-8139too --enable-generic --enable-e1000e --disable-eoe --prefix=/opt/etherlab
```
or
```bash
./configure --disable-8139too --enable-generic --enable-r8169 --disable-eoe --prefix=/opt/etherlab
```

Now you can proceed to the build step. In the same terminal, type:
```bash
make modules -j$(nproc)
make -j$(nproc)
make modules_install
make install
```

Now the ethercat master is installed in ”/opt/etherlab” and has to be configured at application level. Therefore:
```bash
cd /opt/etherlab/
mkdir /etc/sysconfig
cp etc/sysconfig/ethercat /etc/sysconfig/
ln -s /opt/etherlab/etc/init.d/ethercat /etc/init.d/ethercat
chmod +x /etc/init.d/ethercat
systemctl enable ethercat
```
The "systemctl enable" command should start the ethercat process at every kernel boot, but it is a recent feature of kernel 5.xx and may not work all the time (meaning, I have not figured it out yet ;), please let me know if you do!).
Now you have to find the serial of the ethernet port you are going to attach your ethercat devices. To do so, on a different terminal, type `lshw -class network` and note down the _serial_ under the group described as `Ethernet interface`.
Then, in the original terminal, open "/etc/sysconfig/ethercat" (for instance with _gedit_) and edit it with the previously noted information:
```txt
MASTER0_DEVICE="$(YOUR_PCI_SERIAL)"
DEVICE_MODULES="e1000e"
```
or
```txt
MASTER0_DEVICE="$(YOUR_PCI_SERIAL)"
DEVICE_MODULES="r8169"
```

Now we are good to go and we can test if the master can work properly with:
```bash
/etc/init.d/ethercat start
```
You should see the following line printed on the console:
```bash
Starting EtherCAT master 1.5.2 done
```
Additional commmand line tools can be installed by creating the following link:
```bash
ln -s /opt/etherlab/bin/ethercat /usr/local/bin/ethercat
```
At this point, if you reboot the PC, at the startup of the real-time kernel the EtherCAT master will be automatically loaded, so that it can be used right away by any application.