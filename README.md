# HomeLab - November 12th, 2026

This will document my process of setting up my homelab to do penetration testing.


I will be utilizing VMware Workstation Pro for this lab environment.

## Creating first VM:
To create my first VM I will be using the latest Ubuntu LTS iso file, 26.04.1.

I have named this first one Ubuntu fw01 as it will be my main machine representing those connecting to both the current host and the outside world.

For the VM setup I will be utilizing 8GB Memory, 4 processors, 2 cores, and 20 GB of space.

For network adapters I will be using a NAT and a LAN. Lan is connecting to a segment titled "seg-attacker".

I kept most default settings once I selected the iso.

My server name I set to fw01, I also selected the SSH server option.

Once the Ubuntu VM starts up, login and update using `sudo apt update && sudo apt upgrade -y`

Here's a picture of the VM now that it is up and running. I will take a screenshot of the VM here in case that is ever needed.

![](./images/fw01_start.png)