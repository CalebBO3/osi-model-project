# osi-model-project
OSI Model



Overview

OSI Model (Open Systems Interconnection) is a breakdown of seven different layers involving network communications, physical hardware, and user applications.


Project Overview

The OSI Model consists of seven layers, and each layer has a specific job. Instead of looking at networking as one big process, the OSI Model breaks it down step by step. This makes it easier to understand how data travels across a network and where problems can occur. In this project, I will be going over how each of these layers play a part in this model.

	The seven layers of the OSI Model are listed below:

7. Application
6. Presentation
5. Session
4. Transport
3. Network
2. Data Link
1. Physical

OSI Model Layers Explained

Layer 7: Application
The Application layer provides network services to end-user applications like web browsers, e-mails, file transfers, and domain name resolution.

This layer handles things like:
Sending and receiving requests for data
Making sure the network connection is available

Common examples include:
HTTP/HTTPS (websites)
SMTP (email)
FTP (file transfers)
DNS (website name lookups)

 <img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 05_15_28 PM" src="https://github.com/user-attachments/assets/38e21421-03ef-419f-ba48-eec96a151cfd" />



Layer 6: Presentation 
The Presentation layer converts data between the application format and the network format. 

This layer is responsible for:
Formatting data
Encrypting data before it is sent and
Decrypting data when it is received

<img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 05_21_30 PM" src="https://github.com/user-attachments/assets/465b0470-79a1-47d4-b6e1-49118654a282" />


Layer 5: Session 
The Session layer manages the connection between devices. It controls when a session starts, stays active, and ends.

Its main responsibilities include:
Establishing communication sessions
Managing the session during communication
Terminating the session when communication is finished

<img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 05_25_36 PM" src="https://github.com/user-attachments/assets/9bf8aed6-f01b-456e-a22b-fb78ab7bcabd" />



Layer 4: Transport
The Transport layer delivers data between processes on different devices. It handles how data is broken up, sent, and reassembled.

Key responsibilities include:
End to end communications
Error checking
Using port numbers to send data to the correct application

This helps ensure data gets delivered in the correct order and without errors.

<img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 05_29_50 PM" src="https://github.com/user-attachments/assets/959d28ff-39e6-4905-bdd8-b7db6b683dc5" />



Layer 3: Network
The Network layer is responsible for directing data to the correct destination. It uses IP addresses to identify devices on a network.

This layer handles:
Routing data across networks
IP addressing (IPv4 and IPv6)
Choosing the best path for data to travel

<img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 05_34_43 PM" src="https://github.com/user-attachments/assets/57b02331-4ac4-4273-b024-b21bb60f90b6" />



Layer 2: Data Link
The Data Link layer handles communication between devices on the same local network. It ensures data frames are sent to the correct device.

Responsibilities include:
Error detection
MAC address communication
Reliable data transfer over Ethernet or fiber connections

   <img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 05_41_21 PM" src="https://github.com/user-attachments/assets/d7b28433-a78c-4c2f-be7c-6510f3ad6adb" />



Layer 1: Physical
The Physical layer deals with the actual hardware used to transmit data. It sends raw bits as electrical or optical signals through physical media.

Examples include:
Ethernet cables
Fiber optic cables
Network hardware

This layer is responsible for the physical connection itself.

<img width="1536" height="1024" alt="ChatGPT Image Jan 20, 2026, 05_48_02 PM" src="https://github.com/user-attachments/assets/107c57a8-2776-4f75-8c57-4bc501667065" />



Demonstration
This section demonstrates how the OSI Model is used in real-world IT scenarios. Instead of treating networking issues as one large problem, the OSI Model allows IT professionals to troubleshoot issues by narrowing them down to a specific layer.


Scenario 1: Website Will Not Load

Problem: 
A user reports that a website will not load in their web browser.

OSI Layer(s) Involved:

Layer 7 (Application)
Layer 4 (Transport)

Troubleshooting Process:

Verify that the web browser is working properly.
Check if the website is reachable using another browser or device.
Confirm that HTTP or HTTPS traffic is not being blocked.
Check that the correct ports are open.

This helps determine whether the issue is application-related or related to data delivery.



Scenario 2: No Network Connection

Problem: 
A user reports that they have no internet connection at all.

OSI Layer Involved:

Layer 1 (Physical)

Troubleshooting Process:

Check that the Ethernet cable is securely connected.
Verify that the link lights are active on the network port.
Test with a different cable or network port if available.

If the physical connection fails, higher OSI layers will not function.



Scenario 3: Device Cannot Reach Other Networks

Problem:

A computer can connect to the local network but cannot access external websites.

OSI Layer Involved:

Layer 3 (Network)

Troubleshooting Process:

Verify the device has a valid IP address.
Check the default gateway configuration
Test connectivity using tools like ping or tracert.

This isolates the issue to routing or IP configuration.


Demonstration Summary:
These scenarios show how the OSI Model is used as a practical troubleshooting tool in real-world IT support. By identifying which layer is responsible for a problem, professionals can resolve issues faster and more efficiently. 





