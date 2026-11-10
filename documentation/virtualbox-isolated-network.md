# Creating an Isolated Network in VirtualBox

This guide explains how to configure an isolated virtual network using **two network adapters** in Oracle VirtualBox.

The configuration allows Kali Linux and Ubuntu to communicate through a private virtual network while retaining internet access through NAT.

## 🎯 Objectives

- Create an isolated virtual network for cybersecurity labs.
- Configure two network adapters on each virtual machine.
- Provide internet access using NAT.
- Enable direct communication between Kali Linux and Ubuntu.
- Assign static IP addresses to the lab interfaces.
- Verify network connectivity and isolation.

## 🖥️ Network Architecture

Each virtual machine uses two network adapters:

| Adapter | Mode | Purpose |
|---|---|---|
| Adapter 1 | NAT | Internet connectivity |
| Adapter 2 | Internal Network (`CyberLab`) | Isolated communication between VMs |

### Network Topology

```text
                  Internet
                     |
              VirtualBox NAT
                     |
             +-------+-------+
             |               |
          Adapter 1       Adapter 1
             |               |
        +---------+     +---------+
        |  Kali   |     | Ubuntu  |
        |         |     |         |
        +---------+     +---------+
             |               |
          Adapter 2       Adapter 2
             |               |
             +-------+-------+
                     |
              Internal Network
                   CyberLab
```

The `CyberLab` internal network allows the virtual machines to communicate without using the host machine's physical LAN.

## ⚙️ Step 1: Configure Kali Linux

1. Shut down the Kali virtual machine.
2. Open Oracle VirtualBox.
3. Select the Kali VM.
4. Navigate to **Settings → Network**.

### Adapter 1: NAT

- Enable Network Adapter.
- Attached to: `NAT`.

### Adapter 2: Internal Network

- Enable Network Adapter.
- Attached to: `Internal Network`.
- Name: `CyberLab`.

## ⚙️ Step 2: Configure Ubuntu

Repeat the same configuration for the Ubuntu VM.

Navigate to **Settings → Network**.

### Adapter 1: NAT

- Enable Network Adapter.
- Attached to: `NAT`.

### Adapter 2: Internal Network

- Enable Network Adapter.
- Attached to: `Internal Network`.
- Name: `CyberLab`.

**Important:** Both virtual machines must use exactly the same internal network name: `CyberLab`.



<img width="704" height="330" alt="image" src="https://github.com/user-attachments/assets/e7fff721-5a24-44ff-86db-a424ca1accfd" />

<img width="702" height="338" alt="image" src="https://github.com/user-attachments/assets/26edc821-e880-4491-a1cd-a1f30eed304a" />


## 🌐 Step 3: Identify Network Interfaces

Start both virtual machines.

On Kali:

```bash
ip -br addr
```

On Ubuntu:

```bash
ip -br addr
```

Identify the interfaces corresponding to the two adapters.

Example:

| Machine | Interface | Adapter |
|---|---|---|
| Kali | enp0s3 | NAT |
| Kali | enp0s8 | Internal |
| Ubuntu | enp0s3 | NAT |
| Ubuntu | enp0s8 | Internal |

Interface names may differ depending on the VM configuration.

## 📍 Step 4: Assign Static IP Addresses

Use the following addressing scheme:

| Machine | Internal IP | Subnet Mask |
|---|---|---|
| Kali Linux | 192.168.100.20 | /24 |
| Ubuntu Linux | 192.168.100.10 | /24 |

### On Kali Linux

Replace `enp0s8` if your internal interface has a different name.

```bash
sudo ip addr add 192.168.100.20/24 dev enp0s8
sudo ip link set enp0s8 up
```

### On Ubuntu

```bash
sudo ip addr add 192.168.100.10/24 dev enp0s8
sudo ip link set enp0s8 up
```

**Note:** These commands configure temporary IP addresses. They do not automatically survive a reboot. Permanent configuration can be done using NetworkManager or Netplan.

No default gateway is required on the internal interface because the NAT adapter handles internet connectivity.

## 🔍 Step 5: Verify Connectivity

### Test Kali → Ubuntu

On Kali:

```bash
ping -c 4 192.168.100.10
```

### Test Ubuntu → Kali

On Ubuntu:

```bash
ping -c 4 192.168.100.20
```

Successful replies indicate that communication between the two virtual machines is working.

If ping fails, check the interface configuration, IP addresses, and firewall rules.

## 🌍 Step 6: Verify Internet Access

Since Adapter 1 uses NAT, both machines should retain internet connectivity.

Test IP connectivity:

```bash
ping -c 4 8.8.8.8
```

Test DNS resolution:

```bash
ping -c 4 google.com
```

The first command checks connectivity to an external IP address, while the second also verifies DNS resolution.

## 🛣️ Step 7: Inspect the Routing Table

On both machines, run:

```bash
ip route
```

Example:

```text
192.168.100.0/24 dev enp0s8
default via ... dev enp0s3
```

This demonstrates that:

- Traffic destined for `192.168.100.0/24` uses the internal adapter.
- Internet traffic normally uses the NAT adapter.
- The internal network does not require a default gateway.

## 🧪 Step 8: Test the Lab with Nmap

From Kali, scan the Ubuntu machine:

```bash
sudo nmap -sV 192.168.100.10
```

Scan specific ports:

```bash
sudo nmap -p 22,80,8080,9000 192.168.100.10
```

This allows network service enumeration and verifies communication over the isolated network.

## 📚 Key Concepts Learned

| Concept | Description |
|---|---|
| NAT | Provides internet connectivity to virtual machines |
| Internal Network | Creates an isolated virtual network between VMs |
| Static IP | Provides predictable network addressing |
| Subnet Mask | Defines the local network range |
| Routing Table | Determines where network packets are sent |
| Network Isolation | Separates lab traffic from the physical LAN |

## ⚠️ Important Notes

- Both VMs must use the same Internal Network name: `CyberLab`.
- Adapter 1 and Adapter 2 serve different purposes.
- Use internal IP addresses when scanning between the VMs.
- Static IP commands shown above are temporary.
- Host-based firewalls can still block communication.
- VirtualBox Internal Network does not provide internet access by itself.
- NAT and Internal Network are separate virtual networks; the VMs use NAT for internet access and CyberLab for direct lab communication.

## Conclusion

Using two network adapters provides a convenient environment for cybersecurity experiments.

Kali Linux acts as the testing machine, while Ubuntu acts as the target machine. The `CyberLab` internal network provides isolated communication between the virtual machines, while NAT provides internet connectivity.
