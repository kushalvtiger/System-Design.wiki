# Design Fundamentals 
* Foundational System Design Knowledge. 
* Key Characteristics of Systems. 
* Key Components. 
* Existing Tech to build the System. 

# Client-Server Model
* **Client** Request Data or service from the Server
* **Server** provides or processes requests from clients.
* **IP Address** is the address of each machine connected to the public internet.
  * IPv4 consists of 4 numbers between 0 to 255 (4 byte/32-bit number) and Ipv6 consists of 8 numbers between 0 to FFFF (16 byte/128-bit number). 
  * Localhost: 127.0.0.1
  * 192.168.x.y for private network
* **Ports** allow multiple entities to listen on the same machine without colliding. 
  * 2^16 Ports (0-65535) ports are available for an IP Address
  * Usually 0-1023 are reserved for system ports.
  * 22: Secure Shell, 53: DNS lookup, 80: HTTP. 443: HTTPS
* **Domain Name System** handles entities and protocols involved in the translation from domain names to IP Addresses.  

# Network Protocols
* **Internet Protocol** outlines almost all communication over the internet. Other protocols like TCP, UDP, and HTTP are built on top of IP. 
* **Transmission Control Protocol** allows reliable data delivery over a public network by creating a connection through a handshake and streams data through an open connection. Used FTP, SMTP, HTTP, etc.  
* **User Datagram Protocol** allows the lightweight connectionless transfer of packets. Used in TFTP, SNMP, DNS, etc.  
* **Hyper Test Transfer Protocol** is implemented on top of TCP/IP for a request-response communication.   
  * Request Schema 
    `host:
     port: 88, 443
     method: GET, PUT, POST, DELETE, HEAD, CONNECT, OPTIONS, TRACE, PATCH
     headers: pair lists "Content-Type" => "application/json"
     body: sequence of bytes.`
  * Response Schema
    `status code: 200, 301, 302, 401, 403, 404, 500, 502
     headers: pair lists "Content-Length" => 1024
     body: sequence of bytes`
* **IP Packet** is the carrier of data over the network with a header (IP/TCP/HTTP) and a payload 

# Storage
  * **Databases**
  * **Disk** Persistent Hard Disk Drive and Solid State Drive
  * **Memory** Non Persistent Random Access Memory


 






  

 