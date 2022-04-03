When developing scripts, programs, applications, etc., it is important to have standards and best practices to streamline your development.  This page focuses on documenting what those standards and best practices are for Windows and Linux machines.

**Contents**

[VM Dev Environments](#VM-Dev-Environments)

# Dev Machines

## Windows 11 Machines

###Optional Configurations###
**Developer Mode**
If you are not developing Windows Applications you do not need this setting.  However, if you are, take a look at this documentation: [Enable your device for development](https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development)
Windows 11 Settings > Privacy & Security > For Developers > Developer Mode: Toggle On

**OpenSSH Client**
If you plan to SSH to a SSH server on a Mac, Linux, or Windows machine hosting an SSH server, install the OpenSSH Client optional features for Windows 11.
Windows 11 Settings > Apps > Optional Features > View Features > Add an optional feature
Search for "SSH" and check "OpenSSH Client" and hit "Next" and click on "Install".

## VM Dev Environments

Microsoft Windows 11 supports four different virtualization software options: 
1. [VMWare](https://www.vmware.com/products/desktop-virtualization.html)
2. [Hyper-V](https://docs.microsoft.com/virtualization/hyper-v-on-windows/about/)
3. [VirtualBox](https://www.virtualbox.org/)
4. [Parallels](https://www.parallels.com/)

Choose the right option based on your needs and cost-level.  This guide will focus on open-source and zero-cost development solutions not including the cost of the development computer and its operating system.  Note that you do not need Windows 11 Pro / Enterprise to start developing on Windows 11.

Reference: [Get a Windows 11 development environment](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)

### VirtualBox ###
https://brb.nci.nih.gov/seqtools/installUbuntu.html national cancer institute.
https://www.virtualbox.org/manual/ch01.html#intro-installing

https://download.virtualbox.org/virtualbox/

https://linuxize.com/post/how-to-enable-ssh-on-ubuntu-20-04/
https://linuxize.com/post/how-to-set-up-ssh-keys-on-ubuntu-20-04/


Use Shared Folders in VirtualBox
https://net2.com/how-to-share-folders-between-your-ubuntu-virtualbox-and-your-host-machine/