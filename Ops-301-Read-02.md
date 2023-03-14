### What is a Port?
A port is a logical endpoint for communication.
### What does a port scanner send to a port to check the current status?
A port scanner sends a packet of data to a specific place to check its status.
### When a port scanner sends a request to connect, what are the three possible responses? Describe them.
Open: SYN-ACK, Closed: RST packet, cannot be established, Filtered: the port is being filtered by a firewall.
### What is the difference between TCP and UDP?
TCP provides reliable, ordered, and error-checked delivery of data, and is commonly used for applications such as web browsing, email, and file transfer. UDP, on the other hand, is a lightweight protocol that provides faster transmission of data, but without the reliability and error-checking of TCP.
### List and describe the  ports used for the following:
List and describe the ports used for the following:

Telnet - Port 23: Telnet is an older protocol used for remote access to a server. It provides a terminal session, allowing users to access and manage the server's resources remotely.

SSH - Port 22: SSH (Secure Shell) is a secure alternative to Telnet for remote access to a server. It provides encrypted communication between the client and server, making it more secure than Telnet.

DNS - Port 53: DNS (Domain Name System) is used to translate human-readable domain names into IP addresses. Port 53 is used for DNS queries and responses.

SMTP - Port 25: SMTP (Simple Mail Transfer Protocol) is used for sending email messages between servers. Port 25 is used for SMTP communication between mail servers.

HTTP - Port 80: HTTP (Hypertext Transfer Protocol) is used for web browsing. Port 80 is used for HTTP requests and responses.

HTTPS - Port 443: HTTPS (Hypertext Transfer Protocol Secure) is a secure version of HTTP that uses SSL/TLS encryption to protect the data being transmitted. Port 443 is used for HTTPS requests and responses.

RDP - Port 3389: RDP (Remote Desktop Protocol) is used for remote access to a Windows computer. It allows users to access the desktop and applications of a remote computer over a network connection.

Ping - No port: Ping is not a protocol that uses a port number. It uses ICMP (Internet Control Message Protocol) to send and receive packets to test network connectivity and latency.





Sources: [varonis.com](https://www.varonis.com/blog/port-scanning-techniques)

[professormesser.com](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)