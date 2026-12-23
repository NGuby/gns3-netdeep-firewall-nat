# Firewall with Source NAT and Destination NAT in GNS3

A school networking project: a virtual lab with two zones, WAN and LAN, separated by a **Netdeep Secure** firewall that protects a Debian web server running Apache.

The official [GNS3 appliance registry](https://github.com/GNS3/gns3-registry) had no Netdeep Secure template (checked in December 2026), so **I created one myself** for this project.

> **Credits:** huge thanks to [Netdeep Tecnologia](https://www.netdeep.com.br) for giving me a free 30-day Netdeep Secure license for this project! 🙏

## Goals

- **Source NAT:** the web server has a private IP and goes online using the firewall's WAN IP.
- **Destination NAT:** requests to the firewall on port 80 are forwarded to the web server in the LAN.

## Network

![Network diagram](images/1_network_diagram.png)

| Device | Interface | Address | Zone |
|---|---|---|---|
| Firewall | ens3 | 192.168.122.10/24 | WAN |
| Firewall | ens4 | 192.168.48.1/24 | LAN |
| Web server (Debian) | ens3 | 192.168.48.10/24 | LAN |
| Client | ens3 | 192.168.122.20/24 | WAN |
| GNS3 NAT node | | 192.168.122.1 (gateway) | Internet |

## The Netdeep Secure template for GNS3

Since there was no ready-made template, I built it from the firewall's virtual machine disk:

1. Convert the disk to qcow2 with `qemu-img convert`.
2. Create a new QEMU template in GNS3 that uses the converted disk.
3. Apply these settings:

| Setting | Value |
|---|---|
| Type | QEMU |
| Disk format | qcow2 |
| Network adapters | 2 (WAN and LAN) |
| Adapter type | e1000 |
| Console | VNC |

The firewall image is not included in this repository: get it from [Netdeep](https://www.netdeep.com.br).

## Configuration

### 1. Firewall interfaces

`ens3` faces the WAN and uses 192.168.122.1 as its gateway. `ens4` faces the LAN.

![Firewall interfaces and routes](images/4_firewall_interfaces.png)

### 2. Zones and policies

- The WAN zone contains `ens3`; the LAN zone contains `ens4`.
- LAN to WAN: ACCEPT.
- WAN to LAN: ACCEPT, so that forwarded traffic can pass. This is a lab setting; a real network would need a stricter policy.

### 3. Source NAT

Masquerading is enabled on the WAN zone.

![Zones with masquerading enabled on the WAN](images/2_zones_source_nat.png)

### 4. Web server

`/etc/network/interfaces`:

```
auto ens3
iface ens3 inet static
    address 192.168.48.10/24
    gateway 192.168.48.1
    dns-nameservers 8.8.8.8
```

Apache installation, which needs Internet access and therefore working Source NAT:

```
apt update
apt install apache2
```

### 5. Destination NAT

A port forwarding rule on the WAN zone sends port 80/tcp to 192.168.48.10:80.

![Port forwarding rule](images/3_destination_nat.png)

## How to test it

**Source NAT**, from the web server:

```
ping -c 3 8.8.8.8
ping -c 3 google.com
apt update
```

**Destination NAT**, from the client: open `http://192.168.122.10` in a browser. The Apache default page should appear.

## What I learned

- `ip` commands typed by hand are lost on reboot, so the configuration has to be saved in the firewall's web interface and in `/etc/network/interfaces`.
- In my setup the telnet console showed nothing, so I used VNC to reach the virtual machines.

## Next steps

Stricter policies, content filtering and VPN.
