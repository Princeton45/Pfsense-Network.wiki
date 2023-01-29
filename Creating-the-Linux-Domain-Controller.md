## 1. Creating the machine.

The first step is to download the Linux Debian ISO using this [LINK](https://www.debian.org/distrib/). Once it's downloaded, you need to open Vmware and create a new machine with at least 2GB of RAM and 64gb of HDD space. Make sure to use the Debian ISO you just downloaded as the `Installer disk image` file. Additionally, give the machine the `LAN2` network adapter.

![image](https://user-images.githubusercontent.com/28829981/215347928-b35663ab-0c51-4413-9ad2-dbe097d026cd.png)

Turn on the machine and proceed with the installation. Make sure to name the machine as `DC01` and login as the `root` user. When done, you should be brought to the desktop of the OS. 

![image](https://user-images.githubusercontent.com/28829981/215347995-0b3fdc59-998b-4f54-97f6-dac01ec91811.png)

## 2. Setting up the static IP.

For Domain Controllers, it's usually best practice to give them a static IP since the majority of the devices will be talking to the domain controller in which it'll need a consistent TCP/IP.

Give the machine the following static configuration in the `Wired Connection 1` adapter configuration:

* Address: `192.168.3.10`
* Netmask: `/24`
* Gateway: `192.168.3.254` <-- This is the IP address of the LAN2 network interface.
* DNS servers: `192.168.3.10, 192.168.3.254` <-- We want the DNS to point back to our machine and the LAN2 interface.
* Search domains: `dc01.vnetwork.com`




