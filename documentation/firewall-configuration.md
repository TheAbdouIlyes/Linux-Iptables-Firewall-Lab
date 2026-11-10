# Firewall Configuration with iptables

This document explains how to configure and manage an Ubuntu firewall using **iptables**. The objective is to control incoming network traffic and expose only the services permitted by the security policy.

## 1. Lab Environment

| Machine | IP Address | Role |
|---|---|---|
| Ubuntu | `192.168.100.10` | Firewall / Target |
| Kali Linux | `192.168.100.20` | Testing Machine |

Both machines communicate through the VirtualBox internal network `CyberLab`.

## 2. Start the Services

Before configuring the firewall, create two HTTP services on Ubuntu.

```bash
mkdir -p pub int

echo "Public service" > pub/index.html
echo "Internal service" > int/index.html

python3 -m http.server 8080 --directory pub &
python3 -m http.server 9000 --directory int &
```

The services have the following purposes:

| Port | Service | Intended Access |
|---|---|---|
| 8080 | Public HTTP | Everyone |
| 9000 | Internal HTTP | Ubuntu itself only |

Verify that the services are running:

```bash
ss -tlnp
```

## 3. Initial Firewall Configuration

Before applying any rules, inspect the existing firewall configuration:

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

### 3.1 Allow Loopback Traffic

```bash
sudo iptables -A INPUT -i lo -j ACCEPT
```

- `-A INPUT`: Append a rule to the INPUT chain.
- `-i lo`: Match packets arriving through the loopback interface.
- `-j ACCEPT`: Accept matching packets.

**Purpose:** Allows local applications to communicate with services running on the same machine.

### 3.2 Allow Established and Related Connections

```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

- `-m conntrack`: Enables connection tracking.
- `--ctstate ESTABLISHED,RELATED`: Matches packets belonging to established or related connections.
- `-j ACCEPT`: Accepts matching packets.

**Purpose:** Allows responses to connections that have already been established.

### 3.3 Allow Public HTTP Access

```bash
sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
```

- `-p tcp`: Matches TCP traffic.
- `--dport 8080`: Matches packets destined for port 8080.
- `-j ACCEPT`: Allows the traffic.

**Purpose:** Makes the HTTP service on port 8080 accessible to everyone.

### 3.4 Allow SSH Only from Kali

```bash
sudo iptables -A INPUT -p tcp -s 192.168.100.20 --dport 22 -j ACCEPT
```

- `-p tcp`: Matches TCP traffic.
- `-s 192.168.100.20`: Matches packets originating from Kali.
- `--dport 22`: Matches SSH traffic.
- `-j ACCEPT`: Allows matching traffic.

**Purpose:** Restricts SSH access to the Kali machine.

### 3.5 Allow Ping from Kali

```bash
sudo iptables -A INPUT -p icmp --icmp-type echo-request -s 192.168.100.20 -j ACCEPT
```

- `-p icmp`: Matches ICMP traffic.
- `--icmp-type echo-request`: Matches incoming ping requests.
- `-s 192.168.100.20`: Allows requests originating from Kali.
- `-j ACCEPT`: Accepts matching packets.

**Purpose:** Allows Kali to ping Ubuntu while blocking ping requests from other machines.

### 3.6 Set the Default INPUT Policy

```bash
sudo iptables -P INPUT DROP
```

- `-P INPUT`: Changes the default policy of the INPUT chain.
- `DROP`: Silently discards packets that do not match an earlier accepting rule.

**Purpose:** Blocks all incoming traffic that has not been explicitly allowed.

**Important:** Set the default DROP policy only after adding the necessary allow rules. Perform these commands locally on Ubuntu to avoid accidentally losing remote access.

## 4. Verify the Firewall Rules

Display the active INPUT rules:

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

Expected policy:

| Traffic | Expected Behavior |
|---|---|
| Loopback | ACCEPT |
| Established / Related | ACCEPT |
| TCP port 8080 | ACCEPT |
| TCP port 9000 | Local access only |
| TCP port 22 | Kali only |
| ICMP Echo Request | Kali only |
| Other incoming traffic | DROP |

Test connectivity from Kali:

```bash
ping -c 4 192.168.100.10
```

Scan the target:

```bash
sudo nmap -sV -p 22,80,8080,9000 192.168.100.10
```

Test the public service:

```bash
curl http://192.168.100.10:8080
```

Port 9000 should not be accessible remotely, even though the service is running on Ubuntu.

On Ubuntu, test local access:

```bash
curl http://127.0.0.1:9000
```

Expected response:

```text
Internal service
```

## 5. Additional Firewall Experiments

### 5.1 DROP vs REJECT

By default, unmatched traffic is silently dropped by the INPUT policy.

To explicitly reject traffic destined for port 9000:

```bash
sudo iptables -A INPUT -p tcp --dport 9000 -j REJECT --reject-with tcp-reset
```

Compare the results using Nmap:

```bash
sudo nmap -p 9000 192.168.100.10
```

| Action | Behavior | Typical Nmap Result |
|---|---|---|
| DROP | Silently discards packets | Filtered |
| REJECT with TCP reset | Rejects the connection | Closed |

The exact Nmap result depends on the response received and the scan type.

**Observation:** DROP provides less information to the remote sender, while REJECT gives an explicit response and can make troubleshooting easier.

### 5.2 Firewall Logging

To log incoming packets that reach the end of the INPUT chain:

```bash
sudo iptables -A INPUT -j LOG --log-prefix "TP2-DROP "
```

The LOG target records packet information but does not decide whether to accept or drop the packet. Unmatched packets are still dropped by the default INPUT policy.

Inspect the logs:

```bash
sudo dmesg | grep "TP2-DROP"
```

Logged information can include:

- Source and destination IP addresses.
- Source and destination ports.
- Network protocol.
- Incoming interface.
- TCP flags.

**Important:** Rule order matters. A packet accepted or rejected by an earlier rule will not reach this logging rule. Place logging rules before the default DROP policy takes effect on unmatched traffic.

## 6. Reset the Firewall

To restore a permissive baseline and remove the current IPv4 iptables filter rules:

```bash
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT

sudo iptables -F
sudo iptables -X
```

Explanation:

- `-P`: Sets a chain's default policy.
- `-F`: Flushes existing rules.
- `-X`: Deletes user-defined chains.

Verify the reset:

```bash
sudo iptables -L -n -v
```

**Warning:** These commands affect the existing IPv4 iptables configuration, not only rules created for this exercise. They do not reset IPv6 firewall rules or other firewall managers.

## 7. Firewall Persistence

By default, iptables rules are runtime configurations and may disappear after reboot.

To preserve them across reboots, Linux distributions commonly use tools such as `iptables-persistent` and `netfilter-persistent`.

For this exercise, verify whether the rules survive a reboot rather than assuming they are persistent.

## 8. Summary

This exercise demonstrates how iptables can be used to:

- Control incoming network traffic.
- Restrict access to specific services.
- Allow connections from trusted machines.
- Implement a default-deny firewall policy.
- Compare DROP and REJECT behavior.
- Log packets for monitoring and troubleshooting.
- Inspect and reset firewall configurations.