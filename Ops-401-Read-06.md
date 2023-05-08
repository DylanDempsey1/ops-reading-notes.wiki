## You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
- Confidentiality: Ensure that only authorized users can access the files on the server. This can be achieved by implementing strong access control mechanisms, such as user authentication, user permissions, and secure access methods (e.g., VPN, secure file transfer protocols like SFTP or SCP).

- Integrity: Ensure that the files on the server are not tampered with or altered without proper authorization. You can use hashing algorithms (e.g., SHA-256) to create digital fingerprints of the files and monitor any changes. Regularly audit the file system for unauthorized changes, and use intrusion detection systems to detect and prevent malicious activities.

- Availability: Ensure that the files on the server are always accessible to authorized users when they need them. Implement a robust backup and recovery plan, use redundant storage systems, and have a disaster recovery plan in place. Regularly monitor and maintain the file server to ensure optimal performance and uptime.



## Explain how hashing verifies data integrity using non-technical terms. 

Hashing is like creating a unique digital fingerprint for a piece of data (e.g., a file). When you create a hash for a file, the hashing algorithm processes the file's content and generates a fixed-length string of characters. If even a small part of the file's content changes, the hash will be completely different. By comparing the hash of the original file with the hash of the file after it has been transferred or stored, you can verify if the data is still the same or if it has been altered.

## How is hashing and encryption different?


Hashing is a one-way function used for data integrity and authenticity, while encryption is a two-way function used for data confidentiality, with the ability to revert encrypted data back to its original form using a key.