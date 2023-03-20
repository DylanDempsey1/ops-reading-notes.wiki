# Network Address Translation (NAT)

### What is the main purpose for implementing NAT on a network?

allow multiple devices to share a single public IP address. This is useful for conserving IP addresses and for security reasons, as it hides the private IP addresses of devices on the network from the public internet.

### At what layer of the OSI model does NAT happen?
NAT happens at the network layer (Layer 3) of the OSI model, specifically in the Network Address Translation layer.

### What happens to packets when NAT runs out of addresses in the pool of available IPs?
When NAT runs out of addresses in the pool of available IPs, it may result in the inability to establish new connections or the dropping of existing connections. This can cause network downtime and impact the productivity of users.

### What disadvantage does using NAT pose for routers?
One disadvantage of using NAT is that it can create complications for routers. Since NAT alters IP addresses, it can interfere with some network protocols and applications that rely on IP addresses. Additionally, NAT can introduce latency and slow down network performance.

Source: [geeksforgeeks.org](https://www.geeksforgeeks.org/network-address-translation-nat/)