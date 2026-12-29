# Day 39: Malware Traffic Analysis (Real PCAP Investigation)
Date: December 29, 2026


## 1. What I learned
- How to investigate a real malware infection pcap in Wireshark instead of just clean sample traffic.
- How to spot Command and Control (C2) traffic — a pattern where an infected machine keeps contacting an outside server for instructions.
- Why it's unsafe to extract and run any file found inside a malware pcap — looking is fine, running is not.


## 2. What I did
- Downloaded the "Easy as 123" exercise pcap from malware-traffic-analysis.net, unzipped it with the site's password (file: infected_20260228).
- Opened it in Wireshark and analyzed the traffic.
- Found the infected internal host: **10.2.28.88**
- Found the Command and Control (C2) server it was talking to: **45.131.214.85**
- Confirmed the infection was **NetSupport RAT** (Remote Access Trojan) based on the traffic patterns.
- Wrote up my findings, then deleted the malware pcap files afterward instead of keeping them on my system.


## 3. New words
- **C2 (Command and Control)**: A server an attacker uses to send instructions to malware already running on an infected machine.
- **RAT (Remote Access Trojan)**: Malware that gives an attacker remote control over an infected computer, often disguised as legitimate software.
- **Infected host**: The internal machine on a network that has been compromised by malware.


## 4. What was hard
Telling apart normal background traffic from the actual malicious C2 traffic — both can look like ordinary outbound connections at first glance.


## 5. Explain in 2 sentences
In this exercise, a computer on the network (10.2.28.88) was infected with NetSupport RAT, a Remote Access Trojan that let an attacker control it remotely. I found this by spotting its traffic to a Command and Control server (45.131.214.85) in Wireshark, which is the same kind of pattern a SOC analyst looks for when hunting real infections.
