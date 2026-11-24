# HomeLab - November 12th, 2026

This will document my process of setting up my homelab to do penetration testing.

I will be utilizing VMware Workstation Pro and windows terminal for this lab environment.

## Creating first VM:
To create my first VM I will be using the latest Ubuntu LTS iso file, 26.04.1.

I have named this first one Ubuntu fw01 as it will be representing the connecting between the lab environmetn and the outside world.

For the VM setup I will be utilizing 2GB Memory, 2 processors, 1 cores, and 10 GB of space.

For network adapters I will be using a NAT and a LAN. LAN is connecting to a segment titled "seg-attacker".

I kept most default settings once I selected the iso.

My server name I set to fw01, I also selected the SSH server option.

Once the Ubuntu VM starts up, login and update using `sudo apt update && sudo apt upgrade -y`

Here's a picture of the VM now that it is up and running. I will take a snapshot of the VM here in case that is ever needed.

![](./images/fw01_start.png)

---
Now that the VM has been setup, the WAN ip needs to be identified using `ip -br addr`

This gives me an lo, ens33, and ens34. 

lo is the loopback interface, or the connection of the VM referring to itself.

ens33 is the WAN connection automatically configured from DHCP and it got the IPv4 address: 192.168.106.130.

ens34 is the LAN that will be connected to the attacking VM that we will configure ourselves.

In windows terminal this Ubuntu vm can be accessed using ssh kitkat@192.168.106.130.

![](./images/fw01ReachedByWindows.png)

Now to configure the gateway address the next machine will connect on, we need to view the yaml file and make some changes.

The yaml file of interest is found using `ls /etc/netplan`, which showed 00-installer-config.yaml.

Next we can see the contents of the yaml:
```
kitkat@fw01:~$ sudo cat /etc/netplan/00-installer-config.yaml
[sudo: authenticate] Password:
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens33:
      dhcp4: true
      dhcp6: true
      match:
        macaddress: 00:0c:29:bf:f0:f0
      set-name: ens33
    ens34:
      accept-ra: true
  version: 2
```

Right now the LAN connection to our seg-attacker is on ens34 and has no configured ipv4 or ipv6 address. We want to make sure it does not automatically get configured and that we give it its own address.

To do this we will use nano and change it to this:

```
kitkat@fw01:~$ sudo nano /etc/netplan/00-installer-config.yaml
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens33:
      dhcp4: true
      dhcp6: true
      match:
        macaddress: 00:0c:29:bf:f0:f0
      set-name: ens33
    ens34:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      addresses:
        - 10.10.10.1/24
  version: 2
```

## Kali VM Setup:
To make it easy, I will be using the kali VM made for VMWare:

https://www.kali.org/get-kali/#kali-virtual-machines

Once logged in I will update and reset the password.

`sudo apt update && sudo apt full-upgrade -y`

`passwd`

My mouse was not able to be seen until I upgraded the vm harware settings to Workstation 25H2.

Before starting anything else I again took a snapshot of the VM.

Next on the Kali VM it is currently set to NAT so we need to switch that to LAN in Network Adapters and select the "seg-attacker" option that we created in the first VM.

Once selected it will say it has been disconnected from the internet until it is up and running.

Running `ip -br addr` will show us the connection to the switch as eth0.

To create a new address in the subnet 10.10.10.0/24 we use `sudo ip addr add 10.10.10.50/24 dev eth0`

`ping -c 4 10.10.10.1`

To make sure this connection does not get removed by NetworkManager, I will run:

`sudo nmcli connection modify eth0 ipv4.method manual ipv4.addresses 10.10.10.50/24 ipv4.gateway 10.10.10.1`

`sudo nmcli connection up eth0`

To get the connection up as a manual static ip instead of an automatic dhcp address.

Now I will run ping again to ensure the connection is working and then view the routes:

`ip route`

This means that if the kali vm cannot reach the ip then it will send the packet to the fw01 gateway and try.

If you run:
`sudo tcpdump -ni ens34 icmp`
on the Ubuntu VM.

Then run `ping -c 4 8.8.8.8` on the Kali VM.

You can see the attempts to reach google from the kali VM address failed because the google ip 8.8.8.8 was not in a connected network and the google ip address is not a local address in the Ubuntu VM. Since IP forwarding is not enabled, the Ubuntu VM drops the packet so it fails.

![](./images/KaliPingGooglev1.png)

![](./images/UbuntuPingGooglev1.png)

Since we don't want the Ubuntu VM to simply drop the packet we need to enable IP forwarding. To implement this we run:

`echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-router.conf`

`sudo sysctl --system`

`sysctl net.ipv4.ip_forward`

Now that we have set up IP forwarding, we also need to set up IP masquerading in postrouting. The purpose of masquerading is to rewrite the source address, so that when the packet is received by a different location, its source is no longer the inital location. For example, when the Ubuntu VM passes the packet on, the Kali VM's IP (10.10.10.50) becomes the Ubuntu VM's WAN IP (192.168.106.130). This is needed because nothing outside the lab knows how to get back to 10.10.10.50. Instead, replies come back to the Ubuntu VM, which remembers the original sender and passes the reply back to the Kali VM.

`sudo nano /etc/nftables.conf`

Add the lines to the file:

```
table ip nat {
	chain postrouting {
		type nat hook postrouting priority srcnat; policy accept;
		oifname "ens33" ip saddr 10.10.10.0/24 masquerade
	}
}
```

Double check the file is valid:
`sudo nft -c -f /etc/nftables.conf`

Then enable the new policy:
`sudo systemctl enable --now nftables`

After running the tcpdump test again we get the results of it passing the request on to the fw01 interface.

![](./images/KaliPingGooglev2.png)

![](./images/fw01InterfaceForwarding.png)

Kali is set up to now reach ip address, but still has no dns service so to set that up we will use a ipv4.dns through google by running:

`sudo nmcli connection modify eth0 ipv4.dns 8.8.8.8`

`sudo nmcli connection up eth0`

`ping -c 4 google.com`

Now google was able to be resolved by DNS!

## Windows VM Setup:

I downloaded the Windows iso file from:

https://www.microsoft.com/en-us/software-download/windows11

I left the default storage and memory selections for the iso file.

NOTE: You can create a Windows VM without a license key, it will just be missing some of the cosmetic features and display a watermark.

When booting the VM I selected the install Windows. That I don't have a product key and I selected Windows 11 Pro so that way I have the ability to join Windows Active Directory.

I will also be using the Windows Server 2025 edition. This license will be valid for 180 days which is fine for this project!

https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025

For this machine I used 4GB of memory, 2 processors, and default storage.

For this it was a very similar install, just selected the Windows Server 2025 (Desktop Experience).

Now that this has loaded, create an Admin password. Once logged in, make sure to install VMWare tools and change the computer name using `Rename-Computer -NewName dc01 -Restart` at this step as it will be much easier to do right now. Once the computer is renamed make sure to install any Windows updates until it is fully up to date.

## Creating the Server Network:

Following similar instructions for setting up the seg-attacker section we will create one for seg-servers. In the VM settings add a new LAN segment called seg-servers and add the contents of ens38.

![](./images/seg-servers.png)

Now to add this new seg-servers address to the masquerade line:

`kitkat@fw01:~$ sudo nano /etc/nftables.conf`

![](./images/masquerade_seg_servers.png)

Ensure everything ran smoothly:

```
kitkat@fw01:~$ sudo nft -c -f /etc/nftables.conf
kitkat@fw01:~$ sudo systemctl restart nftables
kitkat@fw01:~$ sudo nft list ruleset
```

![](./images/reset_rerun_ubuntu_tables.png)

