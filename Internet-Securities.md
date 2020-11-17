## Internet Security

Internet security relies on specific resources and standards for protecting data that gets sent through the Internet.

## Malware Removal

Malware symptoms are numerous. A device may run slowly, crash, or lock; applications might behave abnormally or not at all; you might experience missing or disappearing files; you might see file attribute or file permission changes; there might be constant storage device activity or constant (greater-than-normal) network activity; your email might be hijacked (in which case you should change your password to something totally different as soon as you notice); you might get access denied messages or security messages; and you might experience removed, corrupted, or renamed system files. 

Here's a list of things to do when attempting to remove Malware.

* Identify malware symptoms.

*  Quarantine the infected system. Disconnect the system from the network or disable the wireless NIC. Do not power the computer off or reboot it.

* Notify the appropriate personnel as dictated in the security policy.

* For Windows machines, disable System Restore by accessing the System Control Panel > select Properties > in the left pane, select System Protection > select the appropriate disk > select Configure > select Turn Off System Protection (Windows 7) or Disable System Protection (Windows 8/10) > OK > OK.

* Remediate the infected system. 

If the system still runs weird, boot the computer via safe mode and run a virus checker from there.

* Schedule antivirus/anti-malware scans and run updates.

* For Windows-based computers, re-enable System Restore. Create a new restore point.

* (MOST IMPORTANT STEP) Educate the user on security best practices.

## Digital Security Certificates

A digital certificate authenticates and secures information. The certificate authority (CA) is the sender (the device or person who originated the communication). A digital certificate typically contains a public key (a key used with a private key so that messages can be unencrypted), sender information, and the length of time the certificate is to be considered valid. Browsers sometimes present security messages related to certificates.

## Firewalls

A firewall protects one or more computers from outside attacks and is used to implement security policies. The concept of a firewall is similar to the concept of a moat with a drawbridge protecting a castle. The castle is the inside network, the moat with the drawbridge is the firewall, and everyone outside the castle is an “attacker.” The drawbridge controls access to and from the castle.

A firewall can be either a software application or hardware, and it should be implemented for any computer that connects to another network, especially a computer that connects to the Internet. A firewall keeps hackers from accessing a computer that connects to the Internet.

## Whitelists And Blacklists

A security concept related to firewalls is whitelists and blacklists. Security measures are commonly implemented based on one of these two methods.

### Whitelist

A whitelist implementation is based on a list of who is allowed in (through the firewall to use a VPN, use an application, enter a secured network closet, and so on). An easy way to remember the whitelist method is to think of your front door at home. Anyone who has a key to the door is allowed in; each person with a key is on the whitelist.

### Blacklist

A blacklist details what users or websites are not allowed. Anyone or any site that is not on the blacklist is allowed in.

## DMZ

In a corporate environment, a firewall, router, or wireless router can be used to create an area called a demilitarized zone (DMZ). Servers such as web servers or application servers can reside in the DMZ. Customers can use a server within the DMZ without having to be let into the part of the network where the sensitive corporate data resides.

A DMZ might also be used to separate IoT devices from the rest of the network.

A DMZ can also be created by using two firewalls, with one firewall connected to the router and the DMZ connected to that firewall and to a second firewall. The second firewall also connects to the internal corporate network. The setup typically looks like this: Internet | firewall | DMZ | firewall | internal corporate network.

## NAT/PAT

Companies use private IP addresses (192.168.x.x, 172.16.x.x through 172.31.x.x, 10.x.x.x) on devices inside the company, but these addresses cannot be routed on the Internet. A network device such as a router or firewall performs network address translation (NAT), which means it translates private IP addresses to public addresses that can be routed over the Internet.

One public address can be used for multiple internal company connections due to port mapping. Port mapping allows the combination of one public address and a specific port number to represent one internal company host. The same public address and a different port number represent a second internal company host. 

## Remote Access To Network Devices

There are three common Remote Access protocols commonly used to remotely accessed devices:

* RDP (Remote Desktop Protocol)  |  Creates a peer-to-peer remote desktop connection from one computer to a remote computer. You might have to enable port forwarding and allow port 3389 in order to connect to the remote device.  |  Reported security issues should be taken into consideration before using RDP.

* SSH (Secure Shell)  |  Uses port 22 to securely log in to a remote network device.  |  An alternative to Telnet that includes strong encryption within the secure channel created between devices.

* Telnet  |  Uses port 23 to access a remote device on the network, such as a router, a server, an access point, or a switch.  |  Telnet uses clear text to send data and passwords. Telnet should not be used unless the network device supports no other remote access protocol. 

## Wireless Network Security Overview (stop at 'MAC Address Filtering')

Security has been a concern when installing wireless networks because originally security was disabled by default and there was lack of knowledge about default passwords and misconfigured wireless settings. Wireless LANs (WLANs) are much more secure today than when they first came out and WLANs are abundant. Wireless LANs may use a security protocol or may be insecure.

Wireless access points (APs) are an integral part of a wireless LAN and are normally mounted in the ceiling or on a wall where they are inconspicuous. Sometimes, they are mounted in or above the ceiling tile in a special enclosure. Networking equipment such as hubs, switches, routers, and servers are locked in a cabinet or behind a locked door in a wiring closet. Customized cabinets can be purchased to secure APs indoors and outdoors.

Data transmitted over air can be in clear text, which means that with special frame capturing software (packet sniffers or analyzers) on a computer with a wireless NIC installed, the data can be captured and viewed. Negotiation between the wireless devices and the AP can be in clear text so that information can be captured. Every frame includes a source MAC address. Someone with a wireless device and free hacking software can capture the frame to use the MAC address to gain access to other resources. (But note that the hackers are not this obvious!) (This is known as session hijacking or MAC spoofing.) By default, most APs transmit their SSIDs in clear text. All these issues must be considered when installing a wireless network.

### Mobile Device Management

MDM software can be used to push application updates, enforce security policies, track, or remotely wipe data or the operating system from the device. A tracking module is available on some mobile devices and is used to track the device and provide recovery/wiping options if the device is lost or stolen. MDM policies vary from one company to another, but they commonly define operating systems supported as well as password and security requirements. 

### Wireless Security

Security on wireless devices has always been a concern, and several options can be used. Here are the most common ones:

    > WEP

    > WPA

    > WPA2

    > TKIP

    > AES

The two types of authentication (for wireless security) are open and shared key. Open authentication allows a wireless network device to send a frame to the access point with the sender’s identity (MAC address). Open authentication is used when no authentication is required. Shared key authentication requires the use of a shared key, which is a group of characters that the wireless network device and access point must have in common. Shared key authentication does not scale well with larger wireless networks because each device must be configured with the shared key authentication (which is time-consuming), the users must be told of the shared key, and their individual stations must be configured for this. Optionally, a server may provide the shared key automatically. Also, when a manually input shared key is used, the key is not often changed, which leads to security issues. 

### WPS

WiFi Protected Setup (WPS) configures the SSID and WPA2 wireless security key for an AP or a client’s devices. It supports 802.11a, b, g, n, and ac devices, including computers, access points, consumer electronics, and phones. The standard allows four ways to configure a wireless network:

    > A personal identification number (PIN) is entered. This PIN is sometimes found on a sticker or display on the wireless product.

    > A USB device attaches to the AP or wireless device to provide configuration information.

    > A button is pushed or clicked. This method is known as push button configuration (PBC).

    > With near field communication (NFC), the wireless device is brought close to the AP (or a device known as the registrar), and the configuration is applied. RFID tags are suited for this method.

### MAC Address Filtering

On wireless networks, MAC address filtering (also known as MAC filtering) allows only the devices that have been manually entered into the access point. MAC filtering is used with a limited number of wireless devices and when those devices’ MAC addresses are known by the person who configured the access point. Any new personnel or wireless devices have to be added to the access point manually to use the wireless network.

### AP Default Settings

All wireless networks have security features. A SOHO AP/router can come with a default password and SSID, but many such devices ask you to change it the first time you access the AP/router. Change both of these settings as soon as the access point is powered on. Default passwords are posted on the Internet, and a hacker could lock out access from the access point. Be careful using older APs that might have no security or the default administrator user ID and password.

### Firmware

Firmware is software that is embedded into a piece of hardware. Firmware can be upgraded in network routers, switches, access points, firewalls, and so on. Companies update firmware as security issues become known, when enhancements become available, or to support new technology. In a corporate environment, it is critical that firmware updates be applied. The process for obtaining and applying firmware updates varies per vendor but is commonly done through a web browser window used to access the network device.

### SSID Broadcasting

The service set identifier (SSID) announces to wireless devices that a particular wireless network is in the area. Most access points are configured for SSID broadcasting. With SSID broadcasting, the access point periodically sends out a beacon frame that includes the SSID. Wireless NICs can detect this SSID automatically and attach to the access point. SSID broadcasting can be disabled as a preventive measure so that the wireless network is not announced in the area.

### Wireless AP Installation Checklist

Many wireless access points have the capability to route. A router, whether standalone or integrated with a wireless point, connects wired and wireless networks together. A router also enables DHCP to service both wired and wireless networks and provides a firewall for network security.

Here's a checklist when installing a wireless AP:



    > What SSID is to be used?

    > What static IP address will be assigned to the device?

    > Is WEP, WPA, WPA-PSK, WPA2-PSK, TKIP, AES, or any other security option enabled?

    > What security key lengths, security keys, or passphrases are used?

    > Is MAC filtering enabled?

    > Is there power available for the access point? Note that some access points can receive power through a Power over Ethernet (PoE) switch.

    > How will the access point be mounted? Is mounting hardware provided with the access point, or does extra equipment have to be purchased?

    > Where should the access point be mounted for best coverage of the wireless network area? Where should the antenna be placed, or how should it be angled? Perform a site survey to determine how to achieve the best performance. Temporarily mount the access point. With a laptop that has a wireless NIC and site survey software, walk around the wireless network area to see the coverage range. The site survey can also be conducted by double-clicking the network icon on the taskbar; the signal strength is shown in the window that appears. Move the access point as necessary to avoid attenuation and obtain the largest possible area coverage.

    > What channel ID will be used?

    > Will the access point connect to the wired network and, if so, is there connectivity available where the access point will be mounted?

### Wireless Security Conclusion

The following list recaps some of the important issues and provides recommendations along with a few suggestions for a more secure wireless network:

    > Change the default SSID and password. Make the password as long as possible and include non-alphanumeric characters.

    > Enable encryption on the access point to the highest level possible while still allowing wireless NIC access. Use authentication when possible.

    > Put the wireless network on its own subnetwork and place it behind a firewall, if possible.

    > In a small company, consider enabling MAC authentication (MAC filtering) for company devices.

    > If supported, authenticate using an authentication server.

    > If the SSID is manually configured, periodically change the SSID.

    > Assign a static IP address to the access point rather than use DHCP for it.

    > Disable remote management on the access point.

    > Place the access point in the center of the wireless network and not next to an outside window.

    > Use wireless network scanning software to test the network security.

    > Require that wireless clients use a virtual private network (VPN) tunnel to access the access point.

    > When using a wireless network such as a hotspot, use a VPN to access a corporate network. When viewing private or financial data, make sure the website uses the HTTPS protocol so that it encrypts the data using Transport Layer Security (TLS) or the older Security Socket Layer (SSL) protocol.

    > If a rogue access point (an unauthorized AP) is found on the network, disconnect the device and confiscate it. Try to determine who owns the device and report the owner to IT security personnel.

Wireless networks have a strong presence today and will continue to do so in the future. The 802.1x and 802.11 standards are constantly being improved to tighten security for wireless networks so that they rival wired solutions.

### Wireless Network Troubleshooting

Troubleshooting wireless networks are sometimes easier than troubleshooting wired networks because of the mobility factor. A laptop with a wireless NIC installed can be used to troubleshoot connectivity, configuration, security, and so on. Most wireless network problems stem from the inconsistent configuration. The standards deployed must be for the lowest common denominator. For example, if a wireless NIC supports only 64-bit WEP encryption, then that is what you must use, even if 128-bit WEP, WPA, or WPA2 is available on some of the cards.

The following list includes general wireless networking tips designed to steer a technician in the right direction. Most of these tips have been discussed in previous sections, but it is nice to have the following troubleshooting list in one spot:

    > Is the SSID correct?

    > Is the wireless NIC seen by the operating system? (Use Device Manager to check.) Check the mobile device for a wireless disable button or use a key to disable/enable the wireless NIC.

    > Is the correct security level enabled?

    > Can any devices attach to the access point? If not, check the access point.

    > Is anything causing interference or attenuation? Check antenna placement.

    > Is there a channel ID overlap problem?

    > If a wireless printer is to be shared across the network, ensure the printer attaches to the company protected wireless network and not the open (guest) wireless network unless you want customers to use the printer.

    > A program from the wireless NIC manufacturer can be installed and used instead of using Windows to control the wireless NIC. If the customer wants to use Windows instead of the software provided, access a command prompt with elevated privileges. At the prompt, type netsh wlan show settings. From the output, determine whether the Windows automatic wireless configuration is disabled. You may have to disable the wireless NIC and uninstall the vendor software to use Windows to control the NIC.

## Guiding Questions

* Why would you boot into Safe Mode to run an antivirus scan?

Malware is less likely to be active when running in safe mode.

* Based on what you’ve learned about processes and how programs are managed in memory, is it a good idea or bad idea to restart a computer after a suspected infection?

It's a bad idea to run a restart after a suspected infection. You typically should disconnect from the internet.

* What is the native antivirus tool for Windows?  How does it compare to other antivirus products?

Microsoft Defender Antivirus. It gives the comprehensive, ongoing, and real-time protection you expect against software threats like viruses, malware, and spyware across email, apps, the cloud, and the web.

* What governs who you should contact in case of malware infection in an organization?

You should contact the appropriate personnel as dictated in the security policy.

* Based on what you've learned about information literacy, what are some problems and benefits of sites that curate a blacklist of 'malicious' hosts?

Protects the company from potential attacks (which can ultimately cause user data to be leaked by hackers).

* HTTP is a cleartext protocol by default.  If you browse to a site such as http://192.168.4.243 over Wifi, from which devices is the communication encrypted (not sent in clear text) if using WPA2?

The router.

* What are three security features you could implement for Wifi security? Explain each one in your own words.

1: You could get antivirus on every operating system within the company. Helps users protect personal data.

2: Have a password policy (change the password after a certain amount of time, the number and types of characters required, and processes for forgotten passwords, such as whether the new password can be given by phone or by email only).

3: Having an acceptable use policy where the company determines who's allowed to have access and for how long.