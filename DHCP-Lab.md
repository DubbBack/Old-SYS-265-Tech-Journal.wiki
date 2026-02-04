### 1) Enable DHCP Server per interface

pfSense GUI:

Services → DHCP Server

Choose the interface (LAN/OPT/DMZ)

Check Enable DHCP server

Set pool range (e.g., 10.0.5.50–10.0.5.200)

2) Set DHCP options

Gateway: usually auto = pfSense interface IP (e.g., 10.0.5.2)

DNS servers: set to AD01’s IP if you want domain name resolution

Domain name: set your AD domain (e.g., colin.local)

3) Static mappings (optional)

Use DHCP Static Mappings for servers/printers