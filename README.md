# SOC-Lab-Wireshark# SOC Lab: Attacker–Victim–Monitor Environment with Wireshark

## Objective
Simulate cyberattacks in a controlled lab and analyze them using Wireshark, mimicking SOC detection workflows.

## Lab Setup
- Attacker: Kali Linux
- Victim: Ubuntu Server (SSH, Apache, MySQL)
- Monitor: Ubuntu Desktop (Wireshark)

## Attack Scenarios
- Nmap reconnaissance
- SSH brute force (Hydra)
- SQL injection (sqlmap)
- DoS (ping flood)

## Detection
Wireshark filters used to identify attack signatures:
- `tcp.flags.syn==1 && tcp.flags.ack==0` → SYN scans
- `ssh` → brute force attempts
- `http contains "UNION SELECT"` → SQL injection
- `icmp` → DoS flood
