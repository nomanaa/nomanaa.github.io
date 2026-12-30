---
title: "Enterprise SOC from Scratch"
date: 2026-12-30 00:00:00 +0000
categories:
  - blog
tags:
  - Security Operations
  - Wazuh
  - VMware Workstation
  - Ubuntu Server
  - Networking
---

# Part 1: Network Architecture, Troubleshooting and Infrastructure Deployment

One of the first problems I ran into while building my Security Operations Centre (SOC) was that my Ubuntu server could access the internet, but I couldn’t connect to it from the Windows machine it was running on.

I thought this would be a good place to start the series. When we talk about security operations, we often jump straight into investigating alerts or writing detection rules. Before I can do either, I need to know how the logs will get to my server and what happens when the server starts running out of resources.

My intention with this series is to give anyone with little or no experience in security operations a chance to follow along as I build an enterprise-style monitoring environment at home. I’ll be using VMware Workstation Pro, Wazuh as my open-source security information and event management (SIEM) platform, and eventually real endpoint telemetry from a few laptops I have at home.

The broader objective is to build a functional security monitoring environment capable of supporting the following activities.

- Centralised security log collection
- Endpoint security monitoring
- Detection engineering
- Threat hunting
- Incident investigation and response
- Threat intelligence integration
- Security automation

First of all, I needed to build the underlying infrastructure. Here’s what I used for the first virtual machine (VM).

- **Hypervisor** — VMware Workstation Pro 17
- **Physical host** — Windows 11 with 16 GB of RAM
- **Guest operating system** — Ubuntu Server 26.04.1 LTS
- **VM name in VMware** — `soc-lab-1`
- **Ubuntu hostname** — `soc-lab-server`
- **SIEM** — Wazuh
- **Network architecture** — Two virtual network interfaces, one NAT and one host-only

I chose Ubuntu Server because I could manage it over SSH and access the Wazuh dashboard from a browser on my Windows host. With 16 GB of RAM to share between Windows and the lab, I had very little reason to run a graphical desktop inside the VM.

I also decided to run the Wazuh manager, indexer and dashboard on the same VM. That kept the number of VMs manageable while I got the lab up and running. The trade-off is that all three components share the same resources. If I take this server down for maintenance, I lose access to all three at once.

---

## Designing the network architecture

I wanted the server to be able to download packages, receive updates and eventually pull in threat intelligence feeds. I also wanted a predictable address I could use to SSH into the server and access the Wazuh dashboard.

I used two VMware networks for this.

1. **NAT (VMnet8)** — The first interface, `ens33`, receives its IPv4 address and default gateway through DHCP. VMware uses network address translation (NAT) to give the VM outbound access through the physical host’s network connection.
2. **Host-only (VMnet1)** — The second interface, `ens37`, has a static IPv4 address. This gives my Windows host and any VMs I connect to VMnet1 a dedicated network for communicating with the SOC server.

One thing worth mentioning is that the Windows host can also communicate with the VM over VMnet8 in a standard VMware NAT configuration. I chose to add VMnet1 so I could keep the lab addresses consistent and decide which VMs would share that network.

Here’s the addressing scheme I ended up with. Both networks use a `/24` subnet mask (`255.255.255.0`).

| Component | Interface | IPv4 address |
| --- | --- | --- |
| VMware NAT gateway | VMnet8 gateway | 192.168.119.2 |
| Windows NAT adapter | VMnet8 | 192.168.119.1 |
| Ubuntu NAT interface | ens33 | 192.168.119.131 (DHCP) |
| Windows host-only adapter | VMnet1 | 192.168.100.1 |
| Ubuntu host-only interface | ens37 | 192.168.100.10 |
| Future Windows VM | VMnet1 (planned) | 192.168.100.20 |
| Future Linux VM | VMnet1 (planned) | 192.168.100.30 |

The distinction between `192.168.119.1` and `192.168.119.2` is important. The first address belongs to the Windows host’s virtual adapter. The second is the gateway Ubuntu uses to reach destinations outside its directly connected networks.

I left the default gateway blank on VMnet1. Ubuntu already knows that `192.168.100.0/24` is directly connected to `ens37`, so it can reach the Windows host at `192.168.100.1` without going through a router. Adding another default gateway here could send outbound traffic down the wrong interface.

This setup lets me avoid bridging the SOC server directly onto my home network. It still has internet access through NAT, and services listening on both interfaces may be reachable through either network. I’ll need to account for that when restricting access to SSH and the dashboard.

There’s also a practical limitation for the laptops I mentioned earlier. A physical laptop on my home Wi-Fi can’t reach VMnet1 by default. I’ll need to provide a controlled network path for agent traffic before I can onboard those devices.

---

## Problems I encountered while deploying the VM

### 1. Troubleshooting connectivity between the host and the VM

The first thing I checked was whether Ubuntu had an IPv4 address on each interface. I ran the following commands from the VMware console.

```bash
ip -br addr
ip -4 route
```

The first command gave me a brief overview of the interfaces and their addresses. The second showed me how Ubuntu would route IPv4 traffic.

This is where I noticed that `ens33` had received an IPv4 address, while `ens37` had none. That explained why the server could access the internet. It was using `ens33` for outbound traffic the whole time. The fact that I could reach the internet told me very little about the state of `ens37`.

I had planned to use static addressing on the host-only network, but I still needed to assign the address inside Ubuntu. Disabling VMware’s DHCP service alone wouldn’t do that for me.

### 2. Finding an available subnet

Before assigning any addresses, I checked which networks my Windows host was already using. I ran these commands in PowerShell.

```powershell
ipconfig /all
route print -4
```

I used `ipconfig /all` to check the addresses and subnet masks assigned to my adapters. I also checked the IPv4 routing table because a VPN can add routes that aren’t obvious from the adapter addresses alone.

For example, if my home Wi-Fi and VMnet1 both used `192.168.100.0/24`, Windows could have two equally specific routes to the SOC server. I’d then be troubleshooting which adapter Windows was using before I could even start looking at Ubuntu.

I settled on `192.168.100.0/24` after checking for overlapping routes. In VMware Workstation Pro, I went to **Edit → Virtual Network Editor → Change Settings → VMnet1**.

- I selected **Host-only** and enabled **Connect a host virtual adapter to this network** so Windows could participate in the lab network.
- I set the subnet IP to `192.168.100.0` and the subnet mask to `255.255.255.0`.
- I disabled **Use local DHCP service to distribute IP addresses to VMs** on VMnet1 because I planned to assign the addresses manually. I left DHCP enabled on VMnet8.

### 3. Configuring the Windows VMnet1 adapter

I pressed **Windows + R** and ran the following command to open Network Connections.

```text
ncpa.cpl
```

I right-clicked **VMware Network Adapter VMnet1** and selected **Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties**.

| Setting | Value |
| --- | --- |
| IP address | 192.168.100.1 |
| Subnet mask | 255.255.255.0 |
| Default gateway | Leave blank |
| DNS servers | Leave blank |

I used `192.168.100.1` for the adapter because `192.168.100.0` identifies the network itself. I didn’t need a DNS server on this adapter since I was connecting directly to the server’s IP address.

I then verified the addresses on both VMware adapters in PowerShell.

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Where-Object { $_.InterfaceAlias -like '*VMnet*' } |
    Format-Table InterfaceAlias, IPAddress, PrefixLength
```

At this point, VMnet8 had `192.168.119.1/24` and VMnet1 had `192.168.100.1/24`. I still needed to configure the Ubuntu side of the connection.

### 4. Assigning a persistent static IP address on Ubuntu

Ubuntu Server uses Netplan to define the network configuration in YAML files. I wanted the same management address to be available after a reboot, so I started by checking the existing configuration.

```bash
ls -l /etc/netplan/
sudo cat /etc/netplan/*.yaml
sudo netplan get
```

Netplan combines configuration from multiple files. If you’re following along and your host-only interface is already defined, update that entry to avoid conflicting settings. Check your interface names as well, since they may differ from mine.

For a separate host-only configuration file, use the following command.

```bash
sudo nano /etc/netplan/99-host-only.yaml
```

I only needed to configure `ens37`. The existing DHCP configuration on `ens33` was already working.

```yaml
network:
  version: 2
  ethernets:
    ens37:
      dhcp4: false
      addresses:
        - 192.168.100.10/24
```

After saving the file, restrict its permissions, check that Netplan can generate the configuration and try the change from the VMware console.

```bash
sudo chmod 600 /etc/netplan/99-host-only.yaml
sudo netplan generate
sudo netplan try
```

[Netplan’s `try` command](https://netplan.readthedocs.io/en/stable/netplan-try/) gives you a window to test the change before confirming it. While the prompt is open, you can run the following command from Windows.

```powershell
ping 192.168.100.10
```

If the configuration works, press **Enter** at the Netplan prompt to keep it. If the test times out, verify the active settings and correct the YAML before rebooting. A failed ping can also mean a firewall is blocking ICMP echo requests.

Back on Ubuntu, these are the checks I’d use to verify both paths.

```bash
ip -br -4 addr
ip -4 route
ip route get 192.168.100.1
ip route get 1.1.1.1
```

The route to `192.168.100.1` should use `ens37` with a source address of `192.168.100.10`. The route to `1.1.1.1` should go through `192.168.119.2` on `ens33`. The useful thing about `ip route get` is that it shows which path Linux would select without sending a packet to the destination.

### 5. Connecting to the server over SSH

Once the addressing was in place, I configured OpenSSH so I could manage the server from Windows without opening the VMware console every time.

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
sudo ss -ltnp 'sport = :22'
```

The last command checks whether TCP port 22 is listening and shows which local addresses it’s bound to. A listener on `0.0.0.0:22`, for example, accepts connections on all local IPv4 interfaces, subject to firewall rules.

From Windows, I could now test the SSH port and connect using my Ubuntu account. Replace `your_username` with your own username.

```powershell
Test-NetConnection 192.168.100.10 -Port 22
ssh your_username@192.168.100.10
```

On the first connection, you can verify the server’s identity by comparing the fingerprint shown in Windows with the matching host key on the VMware console. For an ED25519 key, run the following on Ubuntu.

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

I was now able to SSH into the server from my Windows host. That gave me a much better indication of what was working than a successful ping alone. I had verified the network path, reached the SSH service and authenticated with my account.

---

## Expanding the RAM and storage on Ubuntu Server

Another problem I ran into was resource allocation. The VM initially had two virtual CPUs and a 20 GB virtual disk. Ubuntu reported about 1.6 GiB of usable RAM. What caught my attention was that the root filesystem was only 10 GB.

I’ve run into similar issues at work, where we’d frequently have to allocate more storage because a system was filling up. One of the first questions I ask now is *where exactly is the space running out?*

On Ubuntu, I started by looking at the resources available to the operating system.

```bash
nproc
free -h
df -hT /
lsblk -f
sudo pvs
sudo vgs
sudo lvs
```

My Ubuntu installation used Logical Volume Manager (LVM). The third partition on the disk, `/dev/sda3`, was an LVM physical volume. It contributed storage to the volume group `ubuntu-vg`, which contained the logical volume `ubuntu-lv` mounted at `/`.

This explained the difference between the 20 GB disk I saw in VMware and the 10 GB root filesystem I saw in Ubuntu. The volume group already had about **8.22 GiB of unallocated space**. I could have extended the logical volume straight away, but even using all of that space would have left me with less than 20 GB for Ubuntu and Wazuh combined.

### 1. Increasing the resources in VMware

I shut down the server cleanly before changing the virtual hardware.

```bash
sudo shutdown -h now
```

With the VM powered off, open **VM → Settings → Hardware** in VMware Workstation Pro. These were the target settings for my lab.

| Resource | VMware setting | Reason |
| --- | --- | --- |
| Memory | 8 GB (8192 MB) | Give the indexer more memory while leaving room for Windows on my 16 GB host. |
| Processors | 1 processor with 4 cores | Give the manager, indexer and dashboard four virtual CPUs to share. |
| Hard disk | 60 GB total | Allow more room for the operating system and indexed data while I measure how quickly the lab generates events. |

To increase the virtual disk size, select **Hard Disk → Utilities → Expand**, enter the new **total** capacity and confirm the change. Make sure you have a recoverable backup before modifying the disk or its partitions.

I treated 60 GB as a starting point for this lab. The [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html) currently lists 120 GB for 1–25 agents with 90 days of findings and raw event indexing disabled. With half that disk capacity, I’ll need to measure actual growth before committing to a retention period.

### 2. Extending the partition, logical volume and filesystem

Increasing the virtual disk size in VMware only makes more space available to Ubuntu. There are still a few layers between that disk and the filesystem where Wazuh writes its data.

After starting the VM, check that Ubuntu sees the larger disk and confirm which partition backs the root volume.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
sudo pvs
sudo vgs
sudo lvs -o lv_path,lv_size,devices
```

The following commands are specific to my layout, where `/dev/sda3` was the last partition and the newly available space was directly after it. If your disk or partition names differ, use the values from your own output.

First, install the package that provides [`growpart`](https://manpages.ubuntu.com/manpages/focal/man1/growpart.1.html) if it’s missing, then preview the proposed partition change.

```bash
sudo apt install cloud-guest-utils
sudo growpart -N /dev/sda 3
```

Once you’ve verified that the preview extends the correct partition, grow partition 3 and check its new size.

```bash
sudo growpart /dev/sda 3
lsblk /dev/sda
```

Next, tell LVM that the physical volume is now larger and check how much free space the volume group has gained.

```bash
sudo pvresize /dev/sda3
sudo vgs
```

Finally, [extend the logical volume](https://ubuntu.com/server/docs/how-to-manage-logical-volumes/) and resize the filesystem in the same operation.

```bash
sudo lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv
```

The `-l +100%FREE` option allocates all remaining free space in the volume group to the root logical volume. The `-r` option resizes the filesystem as well.

I used all the free space because this VM was dedicated to Wazuh and I was keeping the data on the root filesystem. The downside is that if the indexed data grows unchecked, it can also consume the space Ubuntu needs to operate. On a larger deployment, I’d consider a separate volume for the indexer so I could manage its capacity independently.

### 3. Verifying the changes

I went back to the same commands I used at the beginning to see what Ubuntu could actually use.

```bash
nproc
free -h
df -h /
sudo lvs
```

| Resource | Before | After |
| --- | ---: | ---: |
| Virtual CPUs | 2 | 4 |
| Usable RAM reported by Ubuntu | 1.6 GiB | 7.2 GiB |
| Root filesystem size reported by `df -h` | 10G | 58G |

With Wazuh deployed, the root filesystem had approximately **42 GiB available**, and I could access the dashboard from a browser on my Windows host.

The figure I’ll be keeping an eye on as I onboard endpoints is how quickly that 42 GiB drops. If I check the available space at the same time each day, I can start estimating how much storage the lab uses per day. I’ll also want to know which log sources account for most of that growth before deciding what to retain and for how long.

That brings me back to why I wanted to start this series with the infrastructure. If a laptop stops sending events tomorrow, I now have a few specific things I can check. Can it reach the server? Is the service listening on the expected interface? Does the server still have room to store the data? Those are questions I’d want to answer before spending time troubleshooting a detection rule.
