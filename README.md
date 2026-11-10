# Linux IPTables Firewall Lab

A practical cybersecurity lab focused on Linux firewall configuration, packet filtering, network scanning, and firewall logging using **Ubuntu, Kali Linux, iptables, and Nmap**.

The objective is to understand how host-based firewalls control incoming traffic, how different firewall actions affect port states, and how defenders can monitor rejected or dropped network traffic.

## 🎯 Objectives

- Understand Linux `iptables` and the INPUT chain.
- Configure firewall rules to control access to specific TCP ports.
- Understand stateful packet filtering using connection tracking.
- Compare `DROP` and `REJECT` firewall actions.
- Analyze port states using Nmap.
- Monitor dropped traffic through firewall logs.
- Understand firewall rule persistence across system reboots.

## 🖥️ Lab Environment

| Component | Description |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Ubuntu Linux |
| Virtualization | Oracle VirtualBox |
| Firewall | iptables |
| Network Scanner | Nmap |
| Connectivity Testing | curl |
| Logging | dmesg / Kernel logs |

### Network Topology

```text
             VirtualBox Internal Network
                       |
              +--------+--------+
              |                 |
         Kali Linux         Ubuntu Linux
         (Attacker)         (Target)
                              |
                         iptables
                         Firewall
                              |
                  +-----------+-----------+
                  |           |           |
               Port 22     Port 8080   Port 9000
                SSH         Public      Internal
                           Web Server   Web Server
```

## 🧪 Lab Exercises

### 1. Initial Service Configuration

Created two temporary HTTP services on the Ubuntu machine using Python's built-in HTTP server.

- **Port 8080:** Public web service.
- **Port 9000:** Internal web service.

```bash
mkdir pub int

echo "Public service" > pub/index.html
echo "Internal service" > int/index.html

python3 -m http.server 8080 --directory pub &
python3 -m http.server 9000 --directory int &
```

Verified connectivity from Kali using:

```bash
sudo nmap -p 8080,9000 TARGET
curl http://TARGET:9000
```

### 2. Firewall Configuration

Configured the Ubuntu INPUT chain to implement the following access policy:

| Port / Traffic | Policy |
|---|---|
| Loopback traffic | ACCEPT |
| Established and related connections | ACCEPT |
| TCP 8080 | ACCEPT from everyone |
| TCP 9000 | ACCEPT from the target itself |
| TCP 22 (SSH) | ACCEPT from Kali only |
| Other incoming traffic | DROP |

The initial rules:

```bash
sudo iptables -A INPUT -i lo -j ACCEPT

sudo iptables -A INPUT \
-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

After adding the required access rules, configured the default INPUT policy:

```bash
sudo iptables -P INPUT DROP
```

Inspected the resulting firewall configuration:

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

**Key concepts:**
- INPUT chain.
- ACCEPT and DROP targets.
- Connection tracking.
- Default firewall policies.
- Source-based filtering.

### 3. Firewall Verification with Nmap

Tested the firewall policy from Kali:

```bash
sudo nmap -p 22,80,8080,9000 TARGET
```

Also tested local access to the internal service from Ubuntu:

```bash
curl http://127.0.0.1:9000
```

**Observations:**

- Port 8080 remained accessible.
- Port 9000 was accessible locally but restricted to external connections.
- SSH access was restricted to the Kali machine.
- Port 80 became filtered even though Apache was still running.

This demonstrated that an active service does not necessarily mean its port is reachable through the network.

### 4. Understanding DROP vs REJECT

Modified the firewall behavior for TCP port 9000:

```bash
sudo iptables -A INPUT \
-p tcp --dport 9000 \
-j REJECT --reject-with tcp-reset
```

Repeated the Nmap scan from Kali.

**Observations:**

| Firewall Action | Expected Nmap State | Behavior |
|---|---|---|
| DROP | Filtered | Silently discards packets |
| REJECT with TCP reset | Closed | Explicitly rejects TCP connection attempts |

**Key takeaway:**

DROP silently ignores incoming packets, while REJECT sends a response indicating that the connection cannot be established.

### 5. Firewall Logging and Traffic Analysis

Added a logging rule to monitor packets reaching the end of the INPUT chain:

```bash
sudo iptables -A INPUT \
-j LOG --log-prefix "TP2-DROP "
```

Generated traffic from Kali:

```bash
sudo nmap -p 1-100 TARGET
```

Inspected the kernel logs on Ubuntu:

```bash
sudo dmesg | grep TP2-DROP
```

**Observations:**

The firewall logs provided information about incoming packets, including:

- Source IP address.
- Destination IP address.
- Source and destination ports.
- Network protocol.
- Incoming interface.

This demonstrated how firewall logging can help defenders identify unexpected traffic and investigate network scans.

### 6. Firewall Rule Persistence

Restarted the Ubuntu virtual machine and inspected the INPUT chain again:

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

**Observation:**

The manually configured iptables rules did not automatically survive the reboot.

**Solution:**

Linux firewall rules configured directly through iptables are normally stored in runtime memory.

On Ubuntu, `iptables-persistent` and `netfilter-persistent` can be used to save and restore firewall rules across reboots.

## 📚 Key Concepts Learned

| Concept | Description |
|---|---|
| INPUT Chain | Controls incoming packets destined for the local machine |
| ACCEPT | Allows matching packets |
| DROP | Silently discards matching packets |
| REJECT | Rejects matching packets with a response |
| ESTABLISHED,RELATED | Allows traffic associated with existing or related connections |
| Loopback | Allows local machine communication |
| Nmap | Identifies reachable hosts and network services |
| Firewall Logging | Records information about matching packets |
| Rule Persistence | Preserves firewall configuration across reboots |

## 🛠️ Skills & Technologies

- **Operating Systems:** Ubuntu Linux, Kali Linux
- **Firewall Administration:** iptables
- **Network Scanning:** Nmap
- **Network Testing:** curl
- **Traffic Analysis:** TCP/IP, ICMP, port filtering
- **Virtualization:** Oracle VirtualBox
- **System Monitoring:** Linux Kernel Logs

## ⚠️ Disclaimer

This project was conducted in an isolated virtual laboratory for educational purposes.

All testing was performed against virtual machines under my control. No external systems or unauthorized networks were targeted.

---

**Project Type:** Cybersecurity / Network Security Lab  
**Focus:** Linux Firewall Administration & Network Traffic Filtering