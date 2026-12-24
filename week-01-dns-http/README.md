## Goal

I used wireshark to see how a computer finds a website and requests a page. A SOC analyst needs to know what a normal traffic looks like so they can be able to identify suspicious traffic.



## DNS Lookup 

This week I captured a DNS lookup for wikipedia.org. My laptop asked the DNS server  for the address, and the server replied with 185.15.58.224.

![DNS answers](Screenshot%202026-12-19%20040611.png)


## HTTP Request
I visited a neverssl.com page, which uses plain HTTP. My browser sent a GET request, the server replied 301 (moved), then 200 OK (page loaded). I was able to read it all in Wireshark because it wasn't encrypted.

![HTTP GET Request](Screenshot%202026-12-23%20034201.png)

![HTTP 200 OK](Screenshot%202026-12-23%20040143.png)


## What I learned

- DNS turns a website name into an IP address.
- An HTTP request has a method, host and path and the server replies with a status code.
- HTTPS matters because plain HTTP can be read by anyone on the network.


## Why this matters for a SOC analyst

Knowing normal DNS and HTTP traffic helps me spot unusual activity, like strange domains or unencrypted data.


