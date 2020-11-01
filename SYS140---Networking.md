## Networking Overview

A network is when two or more devices have the capability to communicate with one another and share resources. These resources can be: communicate via email; browse the Internet; share a printer, modem, or scanner; and access applications and files. Here's a list of different types of networks:

* Personal area network (PAN): Personal devices such as keyboard, mouse, TV, cell phone, laptop, desktop, mobile device, and pocket video games that can communicate in close proximity through a wired or wireless network. Using a Bluetooth keyboard with a PC is an example of a PAN.

* Local area network (LAN): A group of devices that can share resources in a single area, such as a room, home, or building. The most common type of LAN is Ethernet. A LAN can be wired or wireless. The computers in a networked classroom are an example of a LAN.

* Metropolitan area network (MAN): Connectivity between sites within the same city. A MAN connects multiple LANs. MANs can be wireless or can use fiber-optic cable. Multiple college campuses connected in a city are an example of a MAN.

* Wide area network (WAN): A wireless network that consists of an access point and some wireless devices including laptops, tablets, and smartphones. A wireless network can be short range, such as when Bluetooth is used, or have wider coverage, as in a wireless network for a home or business. Wireless bridges might be used to connect devices between two buildings.

* Wireless LAN (WLAN): A wireless network that consists of an access point and some wireless devices including laptops, tablets, and smartphones. A wireless network can be short range, such as when Bluetooth is used, or have wider coverage, as in a wireless network for a home or business. Wireless bridges might be used to connect devices between two buildings.

* Wireless WAN (WWAN): Wireless connectivity for a larger geographic area, using a mix of technologies, such as cellular or WiMAX.

* Wireless mesh network (WMN): Wireless connectivity that is especially good in emergency situations because WMNs do not require traditional access points, pass data between peer radio devices, and can be used over large distances.

## Copper Media

One of the common cabling used to connect devices to networks/network devices would be Copper Media. Copper media comes in two major types: twisted pair and coaxial. 

### Twisted Pair

Twisted pair cable comes in two types: shielded and unshielded. The acronyms used with this type of cable are STP (shielded twisted pair) and UTP (unshielded twisted pair). The most common type of copper media used with computer networking and phone cabling is UTP cable. 

* STP cable has extra foil that provides more shielding. Shielded twisted pair cable is used in industrial settings, such as factories, where extra shielding is needed to prevent outside interference from adversely affecting the data on the cable.

* UTP cable is measured in gauges. The most common sizes of UTP cable are 22-, 23-, 24-, and 26-gauge unshielded twisted pair cables. UTP cables come in different specifications called categories. The most common are categories 5e (which is an enhanced version of 5), 6, and 7. People (and cable manufacturers) usually shorten the name Category to Cat, so Category 5 is spoken of as Cat 5. The other versions would be called Cat 3, Cat 5e, Cat 6, Cat 7, and so on. The categories determine, in part, how fast the network can run.

A special type of UTP or STP cable is plenum cable. A plenum is a building’s air circulation space for heating and air conditioning systems. Plenum cable is treated with Teflon or alternative fire-retardant materials to make it is less of a fire risk. 

The alternative to plenum cable is polyvinyl chloride (PVC) cable that has a plastic cable insulation or jacket. PVC is cheaper than plenum cable, and it can have flame retardant added to make the cable flame retardant if necessary for compliance with building codes. PVC is usually easier to install than plenum cable.

### Terminating Twisted Pair Cable

Twisted pair cable has an RJ-45 connector that has a tang (a little plastic clip) to securely insert the connector into an RJ-45 jack. Tangs frequently get broken, and many times a technician must simply make an Ethernet cable as part of the job. If a tang breaks off, the RJ-45 connector is cut off and a new RJ-45 connector attached. This is known as terminating a cable.

Twisted pair cable used with networking has eight copper wires. The wires are grouped in colored pairs (see Figure 13.10). Each pair is twisted together to prevent crosstalk, which occurs when a signal on one wire interferes with the signal on an adjacent wire.

## Ethernet Concepts

Some issues related to Ethernet include full-duplex and half-duplex transmissions, network slowdowns, and increasing bandwidth. 

Today’s Ethernet networks support speeds of 10 Mbps, 100 Mbps, 1,000 Mbps (1 Gbps), and 10,000 Mbps (10 Gbps). Most Ethernet NICs are 10/100/1,000, which means they can run at either 10, 100, or 1,000 Mbps using full duplex (transmit/receive simultaneously). 

In the term 100BaseT, the 100 means that the network runs at 100 Mbps. The T at the end of 100BaseT means that the computer uses twisted pair cable. The 1000 in 1000BaseT means that 1,000 Mbps is supported. Base means that the network uses baseband technology. Baseband describes data that is sent over a single channel on a single wire. In contrast, broadband is used in cable TV systems, and it allows multiple channels using different frequencies to be covered over a single wire.

Full duplex more than doubles the amount of throughput on a network because of the lack of collisions and because it transmits in both directions simultaneously. Full duplex is used when a switch is used to connect network devices together. Full-duplex connectivity uses four wires (two pairs). Two of the wires are used for sending data, and the other two wires are used for receiving data which creates a collision free environment. Using a switch instead of a hub as a central connectivity device speeds up Ethernet transactions because a switch has more intelligence than a hub and creates a collision-free, full-duplex environment.

## The OSI Model

The seven layers refer to the Open Systems Interconnection (OSI) model, a conceptual framework that describes the functions of a networking or telecommunication system.

* Layer 7 - Application

In the OSI model, this is the layer that is the “closest to the end user”. It receives information directly from users and displays incoming data it to the user. Oddly enough, applications themselves do not reside at the application layer. Instead the layer facilitates communication through lower layers in order to establish connections with applications at the other end. Web browsers (Google Chrome, Firefox) are examples of communications  that rely  on Layer 7.

* Layer 6 - Presentation

The Presentation Layer represents the area that is independent of data representation at the application layer. In general, it represents the preparation or translation of application format to network format, or from network formatting to application format.

* Layer 5 - Session

When two devices, computers or servers need to communicate with one another, a session needs to be created, and this is done at the Session Layer. Functions at this layer involve setup, coordination (how long should a system wait for a response, for example) and termination between the applications at each end of the session.

* Layer 4 – Transport

The Transport Layer deals with the coordination of the data transfer between end systems and hosts. How much data to send, at what rate, where it goes, etc.

* Layer 3 - Network

This layer is responsible for packet forwarding, including routing through different routers.

* Layer 2 – Data Link

The Data Link Layer provides node-to-node data transfer (between two directly connected nodes), and also handles error correction from the physical layer.

* Layer 1 - Physical

This represents the electrical and physical representation of the system. This can include everything from the cable type, radio frequency link (as in an 802.11 wireless systems), as well as the layout of pins, voltages and other physical requirements.

## The TCP/IP Model

It stands for Transmission Control Protocol/Internet Protocol. The TCP/IP model is a concise version of the OSI model. It contains four layers, unlike seven layers in the OSI model. The layers are:

   * Process/Application Layer

   * Host-to-Host/Transport Layer

   * Internet Layer

   * Network Access/Link Layer

### Network Access Layer 

This looks out for hardware addressing and the protocols present in this layer allows for the physical transmission of data.

### Internet Layer

This layer parallels the functions of OSI’s Network layer. It defines the protocols which are responsible for logical transmission of data over the entire network. The main protocols residing at this layer are :

* IP 

Stands for Internet Protocol and it is responsible for delivering packets from the source host to the destination host by looking at the IP addresses in the packet headers. IP has 2 versions:
IPv4 and IPv6. 

* IPv4 is the one that most of the websites are using currently. 

* But IPv6 is growing as the number of IPv4 addresses are limited in number when compared to the number of users.
    
* ICMP 

Stands for Internet Control Message Protocol. It is encapsulated within IP datagrams and is responsible for providing hosts with information about network problems.

* ARP 

Stands for Address Resolution Protocol. Its job is to find the hardware address of a host from a known IP address. ARP has several types: Reverse ARP, Proxy ARP, Gratuitous ARP and Inverse ARP.

### Host-to-Host Layer

This is responsible for end-to-end communication and error-free delivery of data. It shields the upper-layer applications from the complexities of data. The two main protocols present in this layer are Transmission Control Protocol and User Datagram Protocol.

### Application Layer

This is responsible for node-to-node communication and controls user-interface specifications. Some of the protocols present in this layer are: HTTP, HTTPS, etc.

## More IPv4 Addressing

An IP address is broken into two major parts: the network number and the host number. The network number is the portion of an IP address that represents which network the computer is on. All computers on the same network have the same network number. The host address (or host portion of the address) represents the specific computer on the network. All computers on the same network have unique host numbers.

*  Class A IP addresses, the first 8 bits (the first number) represent the network portion, and the remaining 24 bits (the last three numbers) represent the host number.

* Class B IP addresses, the first 16 bits (the first two numbers) represent the network portion, and the remaining 16 bits (the last two numbers) represent the host number.

* Class C IP addresses, the first 24 bits (the first three numbers) represent the network portion, and the remaining 8 bits (the last number) represent the host number.

### VLANs

VLANs is another way to create networks. VLAN is a method used to create multiple networks within a switch. For example, IP phones, PCs, and printers typically connect to a switch, and companies that have switches that support VLANs tend to create separate networks for different types of devices or devices in a particular location.

Benefits of VLANs include the following:

* Separation of networks at Layer 2

* Reduced broadcast messages

* Easier to apply security

* Easier to apply quality of service (QoS)

### Subnet Masks

The subnet mask (sometimes shortened to mask) is a number that a computer uses to determine which part of the IP address represents the network and which portion represents the host. The default subnet mask for a Class A IP address is 255.0.0.0, the default subnet mask for a Class B IP address is 255.255.0.0, and the default subnet mask for a Class C IP address is 255.255.255.0.

## Wireless Networks Overview

A broadband wireless router is designed for home and small-office users.

A wireless network connects computers without using network cables. Computers use radio communications to send data between each other. You can communicate directly with other wireless computers, or connect to an existing network through a wireless AP. When you set up your wireless adapter, you select the operating mode for the kind of wireless network you want.

## Wireless Network Standards

802.11a
	
Came after the 802.11b standard. Has speeds up to 54 Mbps but is incompatible with 802.11b. Operates in the 5 GHz range.

802.11b
	
Operates in the 2.4000 and 2.4835 GHz radio frequency ranges, with speeds up to 11 Mbps.

802.11e

Provides standards related to quality of service.

802.11g
	
Operates in the 2.4 GHz range, with speeds up to 54 Mbps, and is backward compatible with 802.11b.

802.11i

Relates to wireless network security and includes AES (Advanced Encryption Standard) for protecting data.

802.11n
	
Operates in the 2.4 and 5 GHz ranges and is backward compatible with the older 802.11a, b, and g equipment. Speeds up to 600 Mbps using MIMO antennas. Maximum of four simultaneous data streams.

802.11ac
	
Operates only in the 5 GHz range, which makes it backward compatible with 802.11n and 802.11a. Speeds up to 6.93 Gbps. Maximum of eight simultaneous data streams using MU-MIMO antennas.

802.11ad

Also known as WiGig and works in the 60 GHz range. Speeds up to 6.76 Gbps.

## Bluetooth

Bluetooth is an open wireless technology standard for transmitting fixed and mobile electronic device data over short distances.

Bluetooth supports both data and voice transmissions. Up to eight Bluetooth devices can be connected in a piconet or PAN (a small network). Bluetooth has always had security features integrated into it, including 128-bit encryption that uses a modified form of SAFER+ (Secure and Fast Encryption Routine).

## Wireless Network Components

The most common components of a wireless network are wireless NICs, access points, wireless bridges, and wireless routers.

Access point (AP)
	
The central connecting point for a wireless network. Coordinates wireless access for wireless devices. Commonly connects to a wired network.

Wireless bridge
	
A physical device or software that connects two or more networks. Could connect a wireless network to a wired network. An example of a wireless bridge is a building where all devices connect wirelessly to the bridge. The bridge connects to the wired network, which eventually connects to the Internet. Many access points or wireless routers can be placed in bridged mode.

Wireless NIC

Integrated into a wireless device, such as a laptop, smartphone, or tablet.

Wireless router

An AP/router device that normally has both wireless capability and a few wired Ethernet ports.

Major types of wireless NICs include integrated ports, USB, and PCIe. 

A wireless access point (AP) is a device that receives and transmits data from multiple computers that have wireless NICs installed.

A wireless router is used as any router to connect devices between networks such as a home network and the Internet. The switch part of the device is used to create a wired LAN, and each wired device would have an Ethernet cable that runs between the device and the switch port on the wireless router.

## Wireless Network Design

When a wireless network or device is in infrastructure mode, an AP is part of the wireless network. The alternative to infrastructure mode is ad hoc mode, in which two wireless devices communicate directly with one another (without an AP). 

Each access point for a wireless network can handle 30 to 250 wireless devices, depending on the vendor, wireless network environment, amount of usage, and type of data sent. Each AP is assigned a service set identifier (SSID). 

An access point can also be wired to or can connect wirelessly to another AP, have a wired or wireless connection to a wireless repeater (also called a wireless extender), or connect to a wired network. The access point can then relay the transmission from a wireless device to another network or to the Internet through the wired network. If two access points are used and they connect two different wireless networks, two different SSIDs would be used.

### Power over Ethernet (PoE)

Corporate APs are commonly powered through the attached Ethernet cable that goes from the mounted AP to a switch. The switch provides the power through the Ethernet cable, using a standard called Power over Ethernet (PoE). A switch that has PoE capability is sometimes called a PoE switch. If the switch does not support PoE, a PoE injector (sometimes called power injector) is needed to inject DC voltage power.

### Wireless Channel ID

The channel ID (sometimes called a channel) defines at what frequency the access point operates. With APs that have a 2.4 GHz antenna, up to 14 channels are available, depending on where in the world the wireless network is deployed. Each access point must have a different frequency or nonoverlapping channel ID.