# Day 38: Wireshark Display Filters
Date: December 28, 2026


## 1. What I learned
- I learned how to use Wireshark display filters (ip.addr, tcp.port, dns, and http) to cut through background network noise and isolate specific types of traffic, as well as how to inspect packet details to find DNS domain queries and HTTP requests.


## 2. What I did
I captured 18,508 packets of live traffic on my Kali VM (interface eth0) while browsing, then tested four display filters and compared the results:
- `ip.addr == 10.0.2.15` (my own VM's IP) → 18,505 packets (100.0%) — almost everything, since nearly all traffic is to or from my own machine
- `tcp.port == 443` → 5,959 packets (32.2%) — all the encrypted HTTPS/TLS traffic
- `dns` → 195 packets (1.1%) — including a query for `ads.mozilla.org`
- `http` → 2 packets (0.0%) — a GET request to `detectportal.firefox.com` for `/success.txt?ipv4`, answered with `HTTP/1.1 200 OK`

- I also expanded one of the HTTP packets and found the full request details: Host, User-Agent, and the GET method, all inside the packet.


## 3. New words
- **Display Filter**: A rule used in Wireshark to hide irrelevant packets and display only matching traffic, without deleting the underlying capture.
- **DNS (Domain Name System)**: The protocol that translates human-readable domain names into IP addresses.
- **Port 443**: The standard network port used for encrypted HTTPS web traffic.
- **Captive portal check**: What that `detectportal.firefox.com` request actually was — Firefox silently checking if the network needs a login page, which is why it's plain HTTP instead of HTTPS.


## 4. What was hard
- Getting `http` packets to show up at all, since almost every modern website forces HTTPS on port 443 — only Firefox's background captive-portal check used plain HTTP.


## 5. Explain in 2 sentences
- Wireshark display filters act like a search bar for network traffic, letting analysts isolate specific IP addresses, ports, or protocols out of thousands of captured packets. By filtering for protocols like DNS and HTTP and expanding the packet layers, you can see the exact domains and requests a computer is making.
