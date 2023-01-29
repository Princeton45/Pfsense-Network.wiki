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

![image](https://user-images.githubusercontent.com/28829981/215349457-aad40a57-d5a9-4c21-bdab-747a42ca1da9.png)

## Samba for the Domain Controller.

Samba is basically a terminal based software that allows Windows computers and Linux computers to talk to each other and exchange resources. It's so advanced that you can actually setup a Windows Active Directory Domain Controller on the Linux OS and have your Windows machines talk to the Linux Domain Controller.

Samba has a really good guide on setting this up [HERE](https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller), but I will explain the steps I took to set this up.

###  Prerequisite Checks

* Type into the terminal `uname -a` to verify that `dc01` is the hostname.
* Check your DNS file by using this command `nano /etc/resolv.conf`. The `search` should always be your domain, the `nameserver1` should be the IP of the Linux machine and `nameserver2` should be the router.

![image](https://user-images.githubusercontent.com/28829981/215350907-8b73b49a-6672-4b4b-b4cd-f389005f8fc3.png)

* Check your hosts file, and rename the `dc01.VNETWROK.COM` line to the IP address of the computer because by default it populates a random IP address. When done, it should look like mine.

![image](https://user-images.githubusercontent.com/28829981/215351110-b334c079-b9a8-4d15-919f-4d838a51dc87.png)

* Check for updates if any is available by entering `apt-get update`.
* Install the required packages that are needed for the Samba installation. Open the terminal and copy enter this command: `apt-get install acl attr autoconf bind9utils bison build-essential \ debhelper dnsutils docbook-xml docbook-xsl flex gdb libjansson-dev
libacl1-dev libaio-dev libarchive-dev libattrl-dev libblkid-dev libbsd-dev \ libcap-dev libcups2-dev libgnutls28-dev libgpgme-dev libjson-perl \
libldap2-dev libncurses5-dev libpam0g-dev libparse-yapp-perl \ libpopt-dev libreadline-dev nettle-dev perl perl-modules-5.28 pkg-config \ python-all-dev python-crypto python-dbg python-dev python-dnspython python3-dnspython python-markdown python3-markdown \ python3-dev xsltproc zliblq-dev liblmdb-dev lmdb-utils`

##  3. Samba Installation 

We got all the prerequisites done and now we can install the Samba client. Go to you terminal and enter this command `apt install samba krb5-config krb5-user winbind smbclient -y`. A blue screen should pop up asking about `DHCP` in which you need to select `yes`. The `Configuring Kerberos Authentication` screen should pop up and make sure that the `Default Kerberos version 5 realm` is the name of your domain (make sure it's capitalized) and the `Kerberos servers for your realm` should be `dco1.vnetwork.com`.





