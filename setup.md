# Home Lab Setup and Initalization

This markdown file will document my process of configuring and connecting the different VMs that will be used to create my homelab.

## Environment
My host computer is running Windows 11 with 32 GB of RAM and mostly using VMWare Workstation Pro and windows terminal.

### Machine List:
| Role | VM Name | Hostname | OS | Version | Download |
|---|---|---|---|---|---|
| Router | Ubuntu fw01 | fw01| Ubuntu Server | 26.04.1 LTS | [Ubuntu](https://ubuntu.com/download/server)
| Attacker | Kali01 | kali01 | Kali Linux | 2026.3 | [Kali](https://www.kali.org/get-kali/#kali-virtual-machines)
| Client | Windows ws01 | ws01| Windows 11 Pro | 26H2 | [Windows 11](https://www.microsoft.com/en-us/software-download/windows11)
| Domain Controller | Windows Server 2025 dc01 | dc01| Windows Server 2025 | 2025 Standard Evaluation | [Windows Server](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025)

## Build fw01 (Router VM):
The fw01 is the lab's router. It connects the attacker, users, and servers subnets and gives them internet access through the ens33 interface using NAT (connected to my host machine). Further in the lab, this will become the firewall that controls what the attacker subnet can reach on the internal network.

- **Specs:** 2GB RAM, 2 CPUs, 20 GB.
- **Hostname:** fw01
- **OpenSSH Server:** enabled

Everything else was set to default.

Once the Ubuntu VM starts up, login and update using `sudo apt update && sudo apt upgrade -y`

Once confirmed it is running, take a snapshot of the VM.

![](./images/fw01_start.png)

---

#### Create LAN Segments:

1. Enter the VM Settings - You'll notice there is a Network Adapter with a NAT connection meaning the VM is currently set to connect to your host machine.

2. Select "Add..."

3. Select "Network Adapter", "Finish"

4. Open "Network Adapter 2", "LAN Segments..."

5. Create a segment called "seg-attacker"

6. Select "LAN Segment:" and select the new dropdown "seg-attacker"

7. Follow steps 2 thru 6 to add 2 more segments, Network Adapter 3 should have "seg-servers" and Network Adapter 4 should have "seg-users.

![](./images/fw01_segments.png)

---

WAN ip needs to be identified using `ip -br addr`

This gives me an lo, ens33, ens34, ens38, and ens39. 
lo is the loopback interface, or the connection of the VM referring to itself.
ens33 is the WAN connection automatically configured from DHCP and it got the IPv4 address: 192.168.106.130.
ens34, ens38, ens39 hold each subnet's gateway address.

NOTE: I will be using the username kitkat throughout this lab.

TIP: In windows terminal this Ubuntu VM can be accessed using ssh with the username and IP Address: kitkat@192.168.106.130:

![](./images/fw01ReachedByWindows.png)

In order to configure the interfaces, the mac addresses need to be matched to the correct ens name.

1. `ip link` - Lists all the connections and their MAC Address.

2. Read the ens name and view the mac address listed after the "link/ether". - All the MAC addresses should have the same address, except the last two locations: 00:0c:29:bf:f0:##.

3. Select VM Settings

4. "Network Adapter #" (2, 3, or 4)

5. "Advanced..."

6. View the MAC Address listed on the Advanced page and compare that to the listed ens.

![](./images/fw01_segments_advanced.png)

| ethernet | ## | name |
|---|---|---|
| ens34 | fa | seg-attacker |
| ens38 | 04 | seg-servers | 
| ens39 | 0e | seg-users | 

#### Assign the Gateway IPs:

1. Find yaml file: `ls /etc/netplan`

2. View contents of yaml file: `sudo cat /etc/netplan/00-installer-config.yaml`

```yaml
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

3. Edit yaml file: `sudo nano /etc/netplan/00-installer-config.yaml` to reflect this list:

| ethernet | name | Gateway IP |
|---|---|---|
| ens34 | seg-attacker | 10.10.10.1/24 |
| ens38 | seg-servers | 10.10.30.1/24 |
| ens39 | seg-users | 10.10.20.1/24 |

```yaml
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
    ens38:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      addresses:
        - 10.10.30.1/24
    ens39:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      addresses:
        - 10.10.20.1/24
  version: 2
```

4. Apply these changes: `sudo netplan apply`

5. Ensure everything is showing as intended: `ip -br addr`

![](./images/fw01_configured_segments.png)

## Build Kali VM:
To make it easy, I will be using the kali VM made for VMWare Workstation linked in the [Machine List](#machine-list).

### Setup Kali VM:
1. Login using the given password
2. Update the system: `sudo apt update && sudo apt full-upgrade -y`
3. Reset the password: `passwd`
4. Snaptshot VM

NOTE: My mouse was invisible until I upgraded the VM hardware compatability settings to Workstation 25H2.


### Configure Network Settings:

Next on the Kali VM it is currently set to NAT so we need to switch that to LAN in Network Adapters and select the "seg-attacker" option that we created in the first VM.

1. Enter VM Settings
2. Select "Network Adapter"
3. Select "LAN Segment:", seg-attacker.
4. Find the interface name: `ip -br addr` : eth0
5. Create a new address in the subnet 10.10.10.0/24: `sudo nmcli connection modify eth0 ipv4.method manual ipv4.addresses 10.10.10.50/24 ipv4.gateway 10.10.10.1`
6. Apply these changes: `sudo nmcli connection up eth0`
7. Ensure Kali can reach its gateway 10.10.10.1: `ping -c 4 10.10.10.1`

NOTE: Once the segment is selected, it will say it has been disconnected until it is finished loading.

### Enable Routing and NAT on fw01:
1. Kali, view Current Routes: `ip route`

2. Test the IP Route:

Kali checks to see if google or 8.8.8.8 is in its subnet range 10.10.10.0/24 (0-255) and its not so it sends the packet on to fw01.

Ubuntu VM: `sudo tcpdump -ni ens34 icmp`

Kali: `ping -c 4 8.8.8.8`

tcpdump shows the ping arriving on ens34, but 8.8.8.8 is not part of fw01's own address, since IP Forwarding is off, fw01 drops the packet and fails.

![](./images/KaliPingGooglev1.png)

![](./images/UbuntuPingGooglev1.png)

3. Enable IP Forwarding on fw01 Ubuntu VM.

Save: `echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-router.conf`

Reload: `sudo sysctl --system`

Confirm it reports 1: `sysctl net.ipv4.ip_forward`

4. Configure IP Masquerade: `sudo nano /etc/nftables.conf`

Add the lines to the file:

```
table ip nat {
	chain postrouting {
		type nat hook postrouting priority srcnat; policy accept;
		oifname "ens33" ip saddr 10.10.10.0/24 masquerade
	}
}
```

Masquerade swaps the source IP for fw01's WAN IP as packets leave for ens33. For example, when the Ubuntu VM passes the packet on, the Kali VMs IP (10.10.10.50) becomes the Ubuntu VMs WAN IP (192.168.106.130). This is needed because nothing outside the lab knows how to get back to Kali VM (10.10.10.50). Instead, replies come back to the Ubuntu VM, which remembers the original sender and passes the reply back to the Kali VM.

5. Check the file is valid: `sudo nft -c -f /etc/nftables.conf`

6. Then enable the new policy: `sudo systemctl enable --now nftables`

7. Re-test step 2.

The pings now get replies, and tcpdump shows fw01 forwarding them.

![](./images/KaliPingGooglev2.png)

![](./images/fw01InterfaceForwarding.png)

8. Setup Temporary DNS Service on Kali using ipv4.dns:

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

![](./images/restart_ubuntu_tables.png)

Now that this new segment is set up I am going to snapshot this vm again.

Inside the VMWare settings for the DC01 windows server machine we created select the network adapter, LAN with seg-servers that we created and select OK.

Power on the Windows Server machine and we'll set the static IP.

TIP: ctrl-alt-ins will allow you to ctrl-alt-del in the VM without affecting your host machine.

Set the IP and gateway for the server:

`Get-NetAdapter`

`New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.10.30.10 -PrefixLength 24 -DefaultGateway 10.10.30.1`

This creates a gateway with address 10.10.30.1 and gives the server an address of 10.10.30.10.

Then set DNS using google's dns again:

`Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 8.8.8.8`

And make sure the addresses can be reached using ping:

`ping 10.10.30.1`
`ping 8.8.8.8`

Now install the Active Directory role:

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

Once installed take a snapshot as promoting to domain controller makes big changes. The output showed a restart was not required, but I ended up having to before promoting.

To promote this server to domain controller I will be naming it lab.internal and LAB:

`Install-ADDSForest -DomainName "lab.internal" -DomainNetbiosName "LAB" -InstallDns`

The DSRM (Directory Services Restore Mode) password (recovery password) should be a new password, not the Admin Password.

Return to the fw01 ubuntu machine and add another network adapter for seg-users and power on the VM and run `ip -br addr` to get the new adapter name and follow the same steps to create a new set of addresses in range 10.10.20.0/24.

`sudo nano /etc/netplan/00-installer-config.yaml`

---

Windows Client VM:

Set the Network Adapter to LAN seg-users.

login in to localAdmin

Open terminal running as Administrator and run: `Get-NetAdapter`

Ethernet0 is listed so run:

`New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.10.20.10 -PrefixLength 24 -DefaultGateway 10.10.20.1`

`Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.10.30.10`

Now ping 10.10.20.1 and 10.10.30.10 to verify everything is working.

Once working snapshot the ws01 VM.

Add the VM to the domain:
`Add-Computer -DomainName lab.internal -Credential LAB\Administrator -Restart`

Once Restarted, log in as the LAB\Administrator account. Once logged in run whoami and verify its the computer name ws01.

Go back to dc01 VM and run `Get-ADComputer ws01`.

![](./images/admin_user.png)

## Sources: