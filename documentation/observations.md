# Firewall Lab - Observations and Results

This document records the observations made during the firewall configuration and testing exercises using Kali Linux, Ubuntu, Nmap, and iptables.

## 1. Initial Network Discovery

**Objective:** Identify the services and open ports exposed by Ubuntu before applying firewall rules.

**Command executed on Kali:**

```bash
sudo nmap -sV 192.168.100.10
```

### Observations

Record the detected ports and services:

| Port | State | Service | Version |
|---|---|---|---|
| 22 | To be completed | SSH | To be completed |
| 80 | To be completed | HTTP | To be completed |
| 8080 | To be completed | HTTP | To be completed |
| 9000 | To be completed | HTTP | To be completed |

**Analysis:**

- Which services were accessible before configuring the firewall?
- Were ports 8080 and 9000 both reachable?
- What information did Nmap discover about the running services?

## 2. Firewall Policy Testing

**Objective:** Verify that the firewall enforces the configured access policy.

The following rules were applied on Ubuntu:

| Port / Traffic | Firewall Policy |
|---|---|
| Loopback | ACCEPT |
| Established / Related | ACCEPT |
| TCP 8080 | ACCEPT from everyone |
| TCP 9000 | Local access only |
| TCP 22 | ACCEPT from Kali only |
| ICMP Echo Request | ACCEPT from Kali only |
| Other incoming traffic | DROP |

**Command executed on Kali:**

```bash
sudo nmap -sV -p 22,80,8080,9000 192.168.100.10
```

### Results

| Port | Expected Result | Actual Result |
|---|---|---|
| 22 | Open from Kali | To be completed |
| 80 | Filtered | To be completed |
| 8080 | Open | To be completed |
| 9000 | Filtered | To be completed |

**Analysis:**

- Port 8080 remains accessible because it has an explicit ACCEPT rule.
- Port 22 is accessible from Kali because the source IP is explicitly allowed.
- Port 9000 is inaccessible remotely because no rule allows external connections to it.
- Port 80 is blocked by the default DROP policy if no service-specific rule allows it.

## 3. Local vs Remote Service Access

**Objective:** Demonstrate the difference between accessing a service locally and remotely.

### Local test on Ubuntu

```bash
curl http://127.0.0.1:9000
```

Expected response:

```text
Internal service
```

### Remote test from Kali

```bash
curl http://192.168.100.10:9000
```

### Observations

Record whether each request succeeded.

| Test | Expected Result | Actual Result |
|---|---|---|
| Ubuntu → localhost:9000 | Success | To be completed |
| Kali → Ubuntu:9000 | Blocked | To be completed |

**Analysis:**

The loopback interface allows Ubuntu to communicate with its own services. However, this does not automatically allow other machines to access those services.

## 4. DROP vs REJECT Comparison

**Objective:** Understand how different firewall actions affect network communication.

An explicit REJECT rule was added for TCP port 9000:

```bash
sudo iptables -A INPUT -p tcp --dport 9000 -j REJECT --reject-with tcp-reset
```

Nmap test:

```bash
sudo nmap -p 9000 192.168.100.10
```

### Comparison

| Firewall Action | Behavior | Typical Nmap Result |
|---|---|---|
| DROP | Silently discards packets | Filtered |
| REJECT with TCP reset | Sends a rejection response | Closed |

**Analysis:**

- DROP does not send a response to the sender.
- REJECT explicitly informs the sender that the connection is refused.
- Both actions prevent successful access to the service.

## 5. Firewall Logging

**Objective:** Observe packets that reach the logging rule.

Logging rule:

```bash
sudo iptables -A INPUT -j LOG --log-prefix "TP2-DROP "
```

Generate traffic from Kali:

```bash
sudo nmap -p 1-100 192.168.100.10
```

Inspect Ubuntu logs:

```bash
sudo dmesg | grep "TP2-DROP"
```

### Observations

Record the information found in the logs:

- Source IP address:
- Destination IP address:
- Destination port:
- Protocol:
- Incoming interface:

**Analysis:**

Firewall logs provide useful information about incoming traffic. They can help identify connection attempts, unexpected traffic, and possible scanning activity.

**Note:** The LOG target does not block packets. Packets continue through the chain after being logged. In this configuration, unmatched packets are subsequently dropped by the default INPUT policy. Packets handled by earlier rules will not reach this logging rule.

## 6. Final Firewall Verification

**Objective:** Confirm that the configured firewall rules are active and ordered correctly.

Command executed on Ubuntu:

```bash
sudo iptables -L INPUT -n -v --line-numbers
```

Record the final configuration and verify that:

- Loopback traffic is accepted.
- Established and related connections are accepted.
- Port 8080 is accessible.
- SSH is restricted to Kali.
- Ping requests are restricted to Kali.
- Other unmatched incoming traffic is dropped.

## 7. Key Findings

Complete this section after performing all experiments.

1. **Default-deny policy:** A default DROP policy blocks incoming traffic unless explicitly allowed.
2. **Access control:** iptables can restrict access based on protocol, port, and source IP address.
3. **Local services:** A service can remain accessible locally while being inaccessible remotely.
4. **DROP vs REJECT:** Both prevent access, but their network responses differ.
5. **Logging:** Firewall logs help administrators monitor and investigate incoming traffic.

## 8. Conclusion

This laboratory demonstrated how to configure and test an Ubuntu firewall using iptables.

By combining firewall rules with Nmap scanning and packet logging, it was possible to observe how network access changes depending on the configured security policy.

The exercise also highlighted the importance of rule ordering, source-based access restrictions, and monitoring incoming traffic.