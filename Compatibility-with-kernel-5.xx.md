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
2. Download the real-time patch _patch-5.10.120-rt70.patch.xz_ [here](https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/5.10/patch-5.10.120-rt70.patch.xz) and download _patch-5.4.84-rt47.patch.xz_ (it may be in [`older/`] (https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/5.10/older/));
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

### Install EtherCAT Master

To set up an EtherCAT Master application, please open a terminal and follow the instructions below. Further information can be found at original source at https://sourceforge.net/u/uecasm/etherlab-patches/ci/tip/tree/.

```bash
sudo -s
apt install mercurial
gedit ~/.hgrc
```
And add the following lines:
```txt
[extensions]
mq =
[ui]
username = GrabLab <grab.lab@unibo.com>
```

Save, exit, and return to the open terminal:
```bash
cd /usr/src
hg clone -u 33b922ec1871 http://hg.code.sf.net/p/etherlabmaster/code etherlab
hg clone http://hg.code.sf.net/u/uecasm/etherlab-patches etherlab/.hg/patches
cd etherlab
hg qpush -a
```
At this point, we retrieved the source code of EtherCAT master and patched it so that it is compatible with newer kernel versions, up to 4.19, and the relative network card drivers. We have now to configure the source code so that it builds according to our needs (among several available configurations, we will use the _fully-preemptible_ one with generic network devices and drivers, since there is no patch for network drivers for 5.xx kernels).

In the same terminal, type:
```bash
apt-get install dh-autoreconf
./bootstrap
./configure --disable-8139too --enable-generic --enable-rtmutex --disable-eoe --prefix=/opt/etherlab
```
The current version of Ethercat Master is not fully compatible with kernel 5.xx, so we have to do some minor patch ourselves.
In particular, go back to the original terminal and type:
```bash
gedit /usr/src/etherlab/master/cdev.c
```
Go to lines 65 and 259 and substitute `static int eccdev_vma_fault(` with `static unsigned int eccdev_vma_fault(`.

Then, go back to the original terminal and type:
```bash
gedit /usr/src/etherlab/master/device.c
```
Go to line 60 and add the following lines: 
```
void do_gettimeofday(struct timeval *tv)
{
struct timespec64 ts;
ktime_get_real_ts64(&ts);
tv->tv_sec = ts.tv_sec;
tv->tv_usec = ts.tv_nsec;
}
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
Now you have to find the serial of the ethernet port you are going to attach your ethercat devices. To do so, on a different terminal, type `lshw -class network` and note down the _serial_ under the group described as `Ethernet interface`.
Then, in the original terminal, open "/etc/sysconfig/ethercat" (for instance with _gedit_) and edit it with the previously noted information:
```txt
MASTER0_DEVICE="$(YOUR_PCI_SERIAL)"
DEVICE_MODULES="generic"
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