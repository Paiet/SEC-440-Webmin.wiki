# Starting Setup
* 2 Firewalls
  * Hostname: fw01-PanOS
    * IP lab-gw02: 184.171.155.118/24
    * IP: 192.168.204.2
    * IP (lab-gw03): 192.168.2.1/24
      * IP (next hop): 0.0.0.0/0
  * Hostname: fw02-pfsense
    * IP (next hop): 192.168.2.1/24
    * IP LAN: 192.168.150.130
* 1 Windows 10 Education (Desktop) 
  * Hostname: WKS01
    * IP: 192.168.150.100
* 2 Arch Linux
  * Hostname: Arch-client01
    * IP: 192.168.150.50
  * Hostname: Arch-client02
    * IP: 192.168.150.55
  * Preferred DNS Server: 192.168.150.50