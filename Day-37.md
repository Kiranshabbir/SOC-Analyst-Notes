# Day 37: MITRE ATT&CK, Cyber Kill Chain Review, and Wireshark
Date: December 27, 2026

## 1. What I learned
- MITRE ATT&CK is a free playbook made for cybersecurity defenders to spot and stop cyberattacks.
- There are 7 stages of the Cyber Kill Chain:
  1. Reconnaissance (Spying) – Checking which windows are unlocked.
  2. Weaponization (Packing) – Hiding a lockpick inside a fake gift box.
  3. Delivery (Sending) – Leaving the fake gift at the front door.
  4. Exploitation (Breaking In) – Picking the lock when the door opens.
  5. Installation (Hiding Inside) – Sneaking in and hiding in the closet.
  6. Command and Control – Calling the boss to ask what to do next.
  7. Actions (Stealing) – Grabbing the treasure and leaving.
- Wireshark captures live network traffic, showing each packet with details like source/destination IP, protocol, and port.

## 2. What I did
- I revised MITRE ATT&CK and the Cyber Kill Chain and made notes.
- I installed Wireshark on my system, started a capture, browsed a website for about a minute, then stopped it.
- I saw many rows appear quickly, each one a packet — mostly labeled with protocols like TCP, DNS, and HTTP/TLS, along with source and destination IP addresses.

## 3. New words
- Packet: a small piece of data sent over a network.
- Capture: recording network traffic as it happens.
- Interface: the network connection you're capturing from (like Wi-Fi).
- Protocol: the type of traffic being sent (e.g., TCP, DNS, HTTP).

## 4. What was hard
- Nothing was hard today.

## 5. Explain in 2 sentences
- Wireshark lets you see the actual data moving in and out of your computer over the network, packet by packet. Each packet shows details like where it's going, where it came from, and what protocol it's using.
