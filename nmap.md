# Host Discovery & Ping Sweeps

Before scanning ports, identify live hosts on a network to save time and reduce noise.

### Common Discovery Flags

| Flag | Name | Description |
| :--- | :--- | :--- |
| `-sn` | Ping Scan | Disables port scanning; only discovers live hosts. |
| `-Pn` | No Ping | Treats all hosts as online (skips host discovery). Useful when ICMP is blocked. |
| `-PS <ports>` | TCP SYN Ping | Sends an empty TCP packet with the SYN flag set (default port 80). |
| `-PA <ports>` | TCP ACK Ping | Sends an empty TCP packet with the ACK flag set. |
| `-PU <ports>` | UDP Ping | Sends a UDP packet to specified ports (default 40125). |
| `-PR` | ARP Ping | Fastest and most reliable method on a local Ethernet LAN. |

### Practical Examples

```bash
# Standard ARP/ICMP ping sweep of a local subnet
nmap -sn 192.168.1.0/24

# Save live IP addresses to a clean list for further scanning
nmap -sn 10.10.10.0/24 -oG - | awk '/Up$/{print $2}' > live_hosts.txt

# Bypass ICMP blocks using TCP SYN on common ports
nmap -sn -PS22,80,443,3389 10.10.10.0/24
```

> **Tip:** On a local subnet, Nmap automatically uses ARP (`-PR`) unless you specify `--send-ip`.
