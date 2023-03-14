# Ops 301d6 Read 01

## Layers of the OSI Model

### What does OSI stand for?
OSI stands for Open Systems Interconnection. Essentially, it is a 7-layer abstraction model showing how data is transmitted from one person to another across the globe. 

### List the 7 layers of the OSI Model and what each one is responsible for.

1. Physical Layer
        The lowest layer, responsible for the physical connection between any two devices. The phyical layer contains information in the form of bits. The physical layer transmits individual bits from one node to the next.
2. Data Link Layer
        The data link layer is responsible for the node-to-node delivery of the message. The main function of this layer is to make sure data transfer is error-free from one node to another, over the physical layer. When a packet arrives in a network, it is the responsibility of DLL to transmit it to the Host using its MAC address. 
        The functions of the Data Link layer are :  

Framing: Framing is a function of the data link layer. It provides a way for a sender to transmit a set of bits that are meaningful to the receiver. This can be accomplished by attaching special bit patterns to the beginning and end of the frame.
Physical addressing: After creating frames, the Data link layer adds physical addresses (MAC address) of the sender and/or receiver in the header of each frame.
Error control: Data link layer provides the mechanism of error control in which it detects and retransmits damaged or lost frames.
Flow Control: The data rate must be constant on both sides else the data may get corrupted thus, flow control coordinates the amount of data that can be sent before receiving acknowledgement.
Access control: When a single communication channel is shared by multiple devices, the MAC sub-layer of the data link layer helps to determine which device has control over the channel at a given time.
3. Network Layer
        The network layer works for the transmission of data from one host to the other located in different networks. It also takes care of packet routing i.e. selection of the shortest path to transmit the packet, from the number of routes available. The sender & receiver’s IP addresses are placed in the header by the network layer. The functions of the network layer are routing and logical addressing.
4. Transport Layer
        The transport layer provides services to the application layer and takes services from the network layer. The data in the transport layer is referred to as Segments. It is responsible for the End to End Delivery of the complete message. The transport layer also provides the acknowledgement of the successful data transmission and re-transmits the data if an error is found.

At sender’s side: Transport layer receives the formatted data from the upper layers, performs Segmentation, and also implements Flow & Error control to ensure proper data transmission. It also adds Source and Destination port numbers in its header and forwards the segmented data to the Network Layer. 
5. Session Layer
        This layer is responsible for the establishment of connection, maintenance of sessions, authentication, and also ensures security. 
The functions of the session layer are :  

Session establishment, maintenance, and termination: The layer allows the two processes to establish, use and terminate a connection.
Synchronization: This layer allows a process to add checkpoints which are considered synchronization points into the data. These synchronization points help to identify the error so that the data is re-synchronized properly, and ends of the messages are not cut prematurely and data loss is avoided.
Dialog Controller: The session layer allows two systems to start communication with each other in half-duplex or full-duplex.
6. Presentation Layer
        The presentation layer is also called the Translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. 
The functions of the presentation layer are : 

Translation: For example, ASCII to EBCDIC.
Encryption/ Decryption: Data encryption translates the data into another form or code. The encrypted data is known as the ciphertext and the decrypted data is known as plain text. A key value is used for encrypting as well as decrypting data.
Compression: Reduces the number of bits that need to be transmitted on the network.
7. Application Layer
        At the very top of the OSI Reference Model stack of layers, we find the Application layer which is implemented by the network applications. These applications produce the data, which has to be transferred over the network. This layer also serves as a window for the application services to access the network and for displaying the received information to the user. 

### Which layers are the hardware layers?
The hardware layers are the are the physical, data link, and network layer. These layers use hardware to operate.

### Which layers are the software layers?
The software layers are the seesion, presentation, and application layers. These layers are abstracted away from the physical hardware.


### What is Wireshark?
Wireshark is a network protocol analyzer, a tool that allows users to put network traffic under a microscope, assisting a user in network analysis and network security.
### What is a packet?
"Packet" is the name given to a discrete unit of data in a typical Ethernet network. 
### What 3 high-level things does Wireshark accomplish?
Wireshark performs these three major functions: Packet Capture, Filtering, and Visualization.


## Things I want to know more about

What other discreet tools can be used by Kali Linux?

Was Wireshark inspired by Cain and Abel?