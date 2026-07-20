# TOPIC:  MASTER NMAP IN 2 SECONDS

## Nmap (“Network Mapper”) is an open source tool for network exploration and security audit‐
     ing. It was designed to rapidly scan large networks, although it works fine against single
     hosts. Nmap uses raw IP packets in novel ways to determine what hosts are available on the
     network, what services (application name and version) those hosts are offering, what oper‐
     ating  systems  (and  OS versions) they are running, what type of packet filters/firewalls
     are in use, and dozens of other characteristics. While Nmap is commonly used for  security
     audits,  many  systems and network administrators find it useful for routine tasks such as
     network inventory, managing service upgrade schedules, and monitoring host or service  up‐
     time.

     The  output  from Nmap is a list of scanned targets, with supplemental information on each
     depending on the options used. Key among that information is the  “interesting  ports  ta‐
     ble”.   That  table lists the port number and protocol, service name, and state. The state
     is either open, filtered, closed, or unfiltered.  Open means that an  application  on  the
     target  machine  is listening for connections/packets on that port.

## In Kali Linux, Nmap (Network Mapper) is the foundational tool used for network discovery, security auditing, and reconnaissance. It is utilized by penetration testers to identify active hosts on a network, uncover open ports, determine running services and operating system versions, and detect potential vulnerabilities.

## Example Usage: nmap -sV scanme.org
