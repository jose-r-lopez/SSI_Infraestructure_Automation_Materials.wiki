# About my Vagrantfiles

The goal of these files is to create a folder, download them to it, install *Vagrant* (https://www.vagrantup.com/) in your OS (it is multiplatform!), and review and/or modify the files to build a VM automatically adapted to your needs. **NOTE**: Due to the experimental *disks* features, the default version of *Vagrant* that comes with the *Ubuntu* repos (at least until 20.04) cannot run these VMs. **PLEASE USE THE LATEST VERSION VAGRANT AVAILABLE IN THE OFFICIAL VENDOR PAGE** (or remove the disks feature, but then you cannot resize it to your needs :( ). 

## Ubuntu_full 

A full *Ubuntu 18.04* machine VM, 2 cores, 2Gb of RAM and 80Gb of dynamic hard disk. It has been prepared for *VirtualBox*, *Hyper-V* and *VMWare Desktop* (this last one could not be tested). It also includes:
  * Various optimizations for each virtualilzation platform (**NOTE**: in the *VirtualBox* part, one of these optimization might not be implemented in some MAC OS versions, if an error occurs when building the VM, just comment the offending feature line in the file).
  * A custom shared folder (change it at will)
  * Some fancy configuration for the *nano* editor and the TMUX multi-terminal software, including mouse integration, to facilitate editing files (remember that this is a VM for teaching! :)) and the *Midnight Commander* text-based file browser.
  * A custom provision bash script installing: full updates, the XFC4 GUI (yes, I know, but, again, this is a teaching VM ;)), some common tools for our course, a *sudoer* user (*ssiuser*) with a known password (please change it!), *Docker* and *Docker Compose*. It also changes they keyboard layout to Spanish (we are a Spanish University! :D). **PLEASE DO REVIEW THIS FILE BEFORE INSTALLING ANYTHING**, to adapt their contents to your needs. 
  * Some trivial scripts to do common operations without requiring *Vagrant* knowledge: *build* (run first), *run* (run second), *update* (re-provision the VM) and *destroy* (so you have to rebuild it after) the created VM. 

## Ubuntu_cmd_docker

This is a version of the previous VM without the XFCE4 GUI and associated programs and also minimizing the required installation time and space by not installing recommended packages and wiping the apt cache at the end. The goal is that if you export this VM to an .ova the required space is the less possible. *Docker* and *Docker Compose* (and Guest Additions) are still installed for lab fun :)

## Ubuntu_cmd 

A version of *Ubuntu_cmd_docker* without *Docker* and *Docker Compose*. It is a throw-away testing VM with all the *Vagrant* optimizations we implemented. Guest Additions are still installed.

These VMs have been used and tested without problems from over 100 people. They also rely on official repos of all software installed. Hope you find them useful!

## Kali_gui 

This is an VM made from the *kalilinux/rolling*, with GUI, VirtualBox optimizations, typical command line programs and other elements similar to the other VMs. The base box only supports *VirtualBox* and *VMWare* hypervisors. There are three main things to consider though:

- The VM is created from the latest *kalilinux/rolling* box but **its packages are not upgraded** (*apt* package list is updated though). This was done on purpose to have a Kali VM up and running quickly, as updates take a **LONG** time to complete.
- The default user is *vagrant* and the password is *test123...*. Please change the password for continuous usage. There is another *sudoer* user called *ssiuser* but you need to change its password from the command line previously to use it.
- There is an unused partition of 80Gb you can enable with *gparted*/*fdisk* and use it at your will. The base box does not change its main partition size once you resize the disk upon VM creation.

## CentOS_cmd 

A *CentOS 8 Stream* VM fully updated, no GUI, and with the same command-line features as the rest of machines. Please note that:
- The base box only support the *VirtualBox* and *Libvirt* (with *KVM* or *QEMU*) hypervisors. There is a configuration for *libvirt*, but unfortunately it could not be tested.
- If you are using a *VirtualBox* hypervisor, run the *buidvm_vbox.bat* file instead of the *buildvm.bat* to get *VirtualBox Guest Additions* automatically installed.
- You need the latest version of *VirtualBox* to avoid problems if you decide to install the *VirtualBox Guest Additions*, as they are automatically retrieved from the latest available online.
- The user is *vagrant* (sudoer) and its password is *test123...*.

## CentOS_GUI 

A version of the previous VM with the XFCE4 GUI installed. It does not boot to the GUI by default, to enable it you have to run *startx*.

## UbuntuDesktop

This is an *Ubuntu 20.04LTS* updated installation using the same features that the previous Ubuntu VMs, but with a default *Gnome Desktop* and some additional every-day use software that can come handy for several use cases. Please note that this VM is big: 8Gb RAM and 4 cores are requested by default (change these at will). Unfortunately, the base box only supports *VirtualBox* hypervisor:

- ClamTK antimalware
- GIMP image editing 
- Inkscape image editing
- Krita image editing
- Visual Studio Code
- TexMaker for Latex edition
- Microsoft Teams
- Calibre for managing epubs
- OpenShot for video editing
- Okular for file viewing
- Kodi for media playback
- Brave browser for ad-free navigation
- ffmpeg library for console-based media manipulation
- Nmap for network investigation

## Win_scripts 

Due to popular interest, here I have put the *Vagrant* automation scripts in *.bat* format, so they can run on *Windows*. You can replace any scripts from the previous VMs with these if you are in a *Windows* host.

