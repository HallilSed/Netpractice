*This project has been created as part of the 42 curriculum by sehallil.*

# NetPractice

## Description

<u>**NetPractice**</u> is a networking project from the 42 curriculum designed to introduce the fundamentals of computer networking through a series of practical exercises.

The goal of the project is to understand how devices communicate with each other across networks and to configure network diagrams correctly.

Throughout the project, we learn how to:

- Understand IPv4 addressing.
- Calculate network and broadcast addresses.
- Work with subnet masks and CIDR notation.
- Determine valid host ranges.
- Understand the difference between network and host portions of an IP address.
- Configure devices connected through switches and routers.
- Configure default gateways.
- Understand routing tables and routes.
- Determine the appropriate next hop for a packet.
- Understand communication between different networks.
- Analyze forward and reverse packet paths.
- Understand private and public IP addresses.
- Understand the role of routers, switches, interfaces, and gateways.

The project is completed through a training interface containing multiple networking levels. Each level presents a network topology that must be correctly configured to allow communication between the specified devices.

## Instructions

### Running the Training Interface

first of all clone your priject:
e.g
```bash
git clone [your project repo]
```
then:
```bash
cd net_practice
```

The training interface can be launched using the provided `run.sh` script:

```bash
./run.sh
```

The training interface will open in a browser. Each level presents a network configuration that must be completed according to the requirements displayed by the interface. In case the browser did not show automatically, look at the terminal after runnig the command you will see something like (http://0.0.0.0:49152/) you can copy paste it into the browser


#### Exporting Configurations:

After successfully completing a level, export its configuration from the training interface.
There must be 10 exported configuration files, one for each level.
The exported files must be placed directly at the root of the repository.

## Resources

Computer networking tutor: https://www.youtube.com/watch?v=H8W9oMNSuwo&list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ

visual explanation to OSI models: https://www.youtube.com/watch?v=61kRxdZ5p-o&t=1s

Intoduction and explanatio to OSI Models: https://www.imperva.com/learn/application-security/osi-model/

About TCP/IP: https://www.studysmarter.co.uk/explanations/computer-science/computer-network/tcp-ip/

Subnet mask: https://www.techtarget.com/whatis/definition/subnet-mask

This website where you can practice subneting: (https://subnetipv4.com/)

