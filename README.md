# Industrial_scada_networking_project

Industrial Automation and Energy Monitoring System Using Cisco Packet Tracer
1. Introduction
Our project is an Industrial Automation and Energy Monitoring System designed using Cisco Packet Tracer.
The main objective of this project is to design an industrial network in which different devices, such as PLCs, Energy Meters, IP Webcams and Servers, can communicate through a properly designed network infrastructure.
The network is divided into different VLANs to improve network management, security and traffic separation. A firewall is also included to provide controlled communication between the Head Office and the main industrial network.

Components Used
The following components are used in this project:
Cisco 2911 Router
Cisco 2960-24TT Switch
Cisco ASA 5505 Firewall
Server
Four PLCs
Six Energy Meters
Two IP Webcams
Wireless Access Point
Head Office PC

The project uses a Cisco Router and Switch as the main network infrastructure.

Router: Used for communication between different networks and VLANs.
Switch: Connects all wired network devices.
Server: Used as a centralized server for network services.
PLC: Used for industrial automation and control operations.
Energy Meter: Used to monitor electrical energy consumption.
IP Webcam: Used for live monitoring of industrial areas.
Wireless Access Point: Provides wireless connectivity to network devices.
Firewall: Provides network security and controls communication between the Head Office and the main industrial network.
Head Office PC: Used to access and monitor the network from the Head Office.


Energy Meter Wireless Connectivity
In this project, a total of six Energy Meters are used.
In Cisco Packet Tracer, the Energy Meter devices used in this simulation do not provide an Ethernet cable connection option. Therefore, I have connected all six Energy Meters wirelessly through a Wireless Access Point.
All six Energy Meters are planned to be placed in VLAN 10.


Modbus RTU and Modbus TCP Communication
In the proposed industrial network architecture, Modbus communication is considered for data exchange between PLCs and Energy Meters.
Modbus RTU:
Modbus RTU is a serial communication protocol.
It commonly uses RS-485 communication.
It is used for data communication between industrial devices such as PLCs and Energy Meters.
Modbus TCP:
Modbus TCP is an Ethernet-based communication protocol.
It operates over TCP/IP networks.
It is used for data exchange between PLCs, servers and other industrial devices.

. VLAN Segmentation
In this project, the network is divided into different VLANs to separate devices according to their functions.
VLAN segmentation helps improve network organization, management and traffic separation.

VLAN 1 – Existing Network:
Used for the existing network infrastructure and selected switch ports.
VLAN 10 – Energy Meter Network:
Used to separate all six Energy Meters from other network devices.
VLAN 30 – Webcam Network:
Used for connecting and managing the two IP Webcams.
VLAN 40 – Head Office Network:
Used to provide a separate network segment for the Head Office PC.
By separating devices into different VLANs, network traffic can be organized and unnecessary broadcast traffic can be reduced



Advantages of the Project
Centralized network monitoring.
Separate VLANs for different industrial devices.
Better network organization and management.
Wireless connectivity for Energy Meters.
Industrial automation using PLCs.
Remote monitoring using IP Webcams.
Firewall-based network security.
Easy identification of devices through unique IP addresses.
Reduced unnecessary broadcast traffic through VLAN segmentation.
Scalable network architecture for future expansion.


