# Networking Fundamentals Assignment

## 1. OSI Model Layers with Real-World Examples

The OSI (Open Systems Interconnection) model is a conceptual framework used to understand how different networking protocols interact. It consists of seven layers.

1. Physical Layer
This layer deals with the physical connection between devices.

Example:
Ethernet cables, fiber optic cables, and network hardware that transmit raw bits.

Real-world example:
When a computer sends electrical signals through an Ethernet cable to a router.

2. Data Link Layer
Responsible for node-to-node data transfer and error detection.

Example:
MAC addresses are used at this layer.

Real-world example:
A switch uses MAC addresses to send data to the correct device on a local network.

3. Network Layer
Handles logical addressing and routing of packets across networks.

Example:
IP addresses operate at this layer.

Real-world example:
Routers determine the best path to send packets to a destination IP address.

4. Transport Layer
Provides reliable data transfer between systems.

Example:
Protocols such as TCP and UDP operate here.

Real-world example:
TCP ensures that all parts of a downloaded file arrive correctly and in order.

5. Session Layer
Manages communication sessions between applications.

Real-world example:
Maintaining a session between your browser and a web server while you browse a website.

6. Presentation Layer
Responsible for data formatting, encryption, and compression.

Real-world example:
HTTPS encryption when sending secure data over the internet.

7. Application Layer
The layer closest to the user where network applications operate.

Example:
Web browsers, email clients, and FTP software.

Real-world example:
Using a web browser to access a website.


## 2. Subnetting Calculation

Example IP Address: 192.168.1.0/24

Using a subnet mask of /26 we can divide the network into 4 subnets.

Subnet Mask: 255.255.255.192

Results:

Subnet 1  
Network Address: 192.168.1.0  
Usable Range: 192.168.1.1 – 192.168.1.62  
Broadcast Address: 192.168.1.63  

Subnet 2  
Network Address: 192.168.1.64  
Usable Range: 192.168.1.65 – 192.168.1.126  
Broadcast Address: 192.168.1.127  

Subnet 3  
Network Address: 192.168.1.128  
Usable Range: 192.168.1.129 – 192.168.1.190  
Broadcast Address: 192.168.1.191  

Subnet 4  
Network Address: 192.168.1.192  
Usable Range: 192.168.1.193 – 192.168.1.254  
Broadcast Address: 192.168.1.255  

Subnetting helps divide large networks into smaller, more efficient segments.



## 3. TCP/IP Protocol Suite in a Real-World Scenario

A good example of TCP/IP operation is loading a webpage.

Step 1: Application Layer  
A user enters a website URL in a browser. The browser sends an HTTP request to the web server.

Step 2: Transport Layer  
TCP breaks the request into smaller segments and ensures reliable delivery.

Step 3: Internet Layer  
Each segment is assigned an IP address so routers know where to send the data.

Step 4: Network Access Layer  
The data is transmitted through the physical network (Wi-Fi or Ethernet).

Step 5: Server Response  
The web server processes the request and sends back the webpage data using the same layers in reverse order.

Step 6: Page Display  
The browser receives all packets, reassembles them, and displays the webpage to the user.

This layered approach ensures reliable communication across different networks and devices.