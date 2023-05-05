## List 2 differences between firewalls and an IDS.
Firewalls are designed to control and filter incoming and outgoing network traffic based on predefined security rules. They help prevent unauthorized access to or from a network, acting as a barrier between a trusted and an untrusted network.

An IDS, on the other hand, is designed to monitor and analyze network traffic or system activities to detect potential security threats, such as malicious activities or policy violations. It doesn't block traffic but instead provides alerts when suspicious activities are detected.

## Under what circumstances would you choose a network-based IDS over a host-based IDS?

When monitoring an entire network: A NIDS monitors traffic across the entire network, making it suitable for detecting attacks targeting multiple systems or network-wide security incidents. In contrast, a HIDS focuses on a single host, making it less suitable for broad network monitoring.

## Name 3 major drawbacks of NIDS.

a. Limited visibility into encrypted traffic: NIDS may not be able to analyze encrypted traffic (e.g., HTTPS, VPN), making it challenging to detect threats in such data streams.

b. False positives and negatives: NIDS can generate false positives (alerting on non-malicious activities) and false negatives (failing to detect actual threats), which may lead to unnecessary security alerts or undetected security incidents.

c. Performance impact: NIDS can introduce latency and degrade network performance, especially in high-traffic environments or when configured with complex detection rules. This may affect the overall user experience and network efficiency.