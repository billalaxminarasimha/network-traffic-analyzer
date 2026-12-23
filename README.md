# network-traffic-analyzer
My practice project in cyber security I captured network traffic in my own lab checked the packets and found suspicious activity like port scanning and plain text passwords.

## What I wanted to do
1. Capture network traffic
2. Inspect Packets
3. Identify suspicious activity

## My lab
I used Kali Linux and Metasploite on my laptop.

## Tools
Wireshark, Scapy, Nmap

## What I did
I sent ping, nmap scan, web and FTP traffic from Kali to Metasploite. I captured it in Wireshark and checked it with filters and Scapy.

## What I found
- Ping got a reply, so the machine was on
- Nmap tried many ports, which is a port scan
- I could read the web data
- I could see the FTP password in plain text

## How to stay safe
Use a firewall, close ports you don't need, and use HTTPS and SFTP.

## Screenshots
![Ping](evidence/1-ping.png)
![Port Scan](evidence/2-scan.png)
![Web](evidence/3-http.png)
![FTP](evidence/4-ftp.png)
![Scapy](evidence/5-scapy.png)

## What I learned
How to capture packets, use filters and spot a port scan.
