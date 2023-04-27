Name the three main components which make up PKI.
How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.
What is the main weakness of the PKI architecture?

he three main components of PKI (Public Key Infrastructure) are:

Certificate Authority (CA): The CA issues digital certificates to verify the identity of an entity or individual.

Registration Authority (RA): The RA verifies the information provided by the entity or individual requesting a digital certificate from the CA.

Certificate Store: This is where the digital certificates are stored.

PKI plays a vital role in securing online communication between your browser and a web server. It uses encryption and digital certificates to ensure that data transmitted between the two is private and secure. When you visit a website, your browser requests a digital certificate from the server. This certificate contains a public key that is used to encrypt the data sent from your browser to the server. Only the server has the private key to decrypt this data. This process ensures that the data remains confidential and cannot be intercepted by any third party.

However, the main weakness of the PKI architecture is the reliance on trusted authorities. If a CA is compromised or issues a fraudulent certificate, it can lead to a security breach. Additionally, if the private key of a digital certificate is compromised, it can result in unauthorized access to sensitive information. Therefore, it is essential to ensure that the trusted authorities are reliable and the private keys are secure.