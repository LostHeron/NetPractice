This project has been created as part of the 42 curriculum by jweber 

# Description

This project is meant to learn basic concept about the networking world such as:
- TCP/IP addressing
- subnet masks
- default gateways
- routers
- switches
- OSI layers

# Instruction

## run the training interface

To start the training interface:
1. download the file attached to the project's page
2. extract the archive
3. finally, the run the bash script 'run.sh', it will launch the page in your default web browser 

now you can start to train on the interface, which consists of 10 non-working diagram, that you need to fix.

In each exercise, you can use the 'check' button to verify if your solution works.

## export configurations

Once an exercise works, you can use the 'get my config' button to get a file you need to submit in your repository.

## submission and requirement

In your repository, you must put the ten file for each level you completed. All the files must be at the root of the repository.

# Resources

## IA usage (required by subject): None

## Sources:

- playlist CCNA from networkchuck: https://www.youtube.com/watch?v=S7MNX_UD7vY&list=PLIhvC56v63IJVXv0GJcl9vO5Z6znCVb1P
- https://www.ibm.com/docs/en/aix/7.2.0?topic=protocol-tcpip-addressing
- https://en.wikipedia.org/wiki/Transmission_Control_Protocol
- https://en.wikipedia.org/wiki/IP_address

## TCP/IP addressing

The network is a wide domain, here I explain some of the key concept needed to understand it a bit better.

A brief explanation, is that, to identify a device over Internet, we uses what we call IP (Internet Protocol). 

If you want to communicate to a server or another computer, this is basically what you will use to know where to send the data.

To use an analogy, to send a post card to your friend, you need to know his address, this is the same here, to send data to another computer you need to know its IP.

There is different versions, and most commonly known / used are:
 - IPv4 (IP version 4), this is used everywhere.
 - IPv6 (IP version 6), a new version to correct limitation of IPv4.

In the following, we only explain IPv4.

IPv4 consist of four numbers separated by dot ('.'), for example: 192.168.1.24 could be the IP address of your computer.

The TCP/IP adessing is a scheme that allows users and applications to identify a specific network or host with which to communicate.


## Subnet masks

Subnet mask works together with the IP address. it consists of 32 bits, In decimal form, it is represented with 4 numbers between 0 and 255 serparated by a dot ('.'). It tells us which part of an IP address is network portion and which is Host portion.

Basically each bit of a submask have the corresponding bit of the IP address. If the subnet mask bit is one, it means the corresponding bit of the IP address must not change to stay in the same network. On the contrary, if the bit of the submaks is 0, it means the corresponding bit in the IP address can change to represent a different IP address on the same network.

Will be better with an example, imagine the following: 
- IP address : 192.168.1.10
- subnet mask : 255.255.255.0

if we represent both number in a table:

| | | | | |
|----|----|----|----|----|
192.168.1.10: |1 1 0 0 0 0 0 0|1 0 1 0 1 0 1 1|0 0 0 0 0 0 0 1|0 0 0 0 1 0 1 0|
255.255.255.0:|1 1 1 1 1 1 1 1|1 1 1 1 1 1 1 1|1 1 1 1 1 1 1 1|0 0 0 0 0 0 0 0|

Here the subnet mask tells us the 3 first number of the IP address represent the network portion, meaning that the range of IP address from 192.168.1.0 to 192.168.1.255 represent one network. 

For example, 192.168.1.10 and 192.168.1.25 are two IP adress of to devices on the same network. On the other side if we change a value in the 3 first byte, it will represente another network, for example, 192.168.5.10 and 192.168.1.11 are two address that are not on the same network.


A subnet mask, if we represent it in binary form, a subnet mask will always be some (or zero) ones follows by zeros. but never an alternates of ones and zeros.

Example of correct submask:

| | | | |
|----|----|----|----|
|1 1 1 1 1 1 1 1|1 1 1 1 1 1 1 1|1 1 1 1 0 0 0 0|0 0 0 0 0 0 0 0|
|1 1 1 1 1 1 1 1|1 1 1 1 1 1 1 1|1 1 1 1 1 1 1 1|0 0 0 0 0 0 0 0|
|1 1 1 1 1 1 1 1|1 1 1 1 1 1 1 1|1 1 1 1 1 1 1 1|1 1 0 0 0 0 0 0|

Example of INcorrect submask:

| | | | |
|----|----|----|----|
|1 1 1 1 1 1 1 1|1 1 0 0 0 0 1 0|1 1 1 1 0 0 0 0|0 0 0 0 1 0 0 0|
|0 0 0 0 0 1 1 1|1 1 1 1 1 1 1 1|1 1 1 1 1 1 1 1|0 0 0 0 0 0 0 0|
|1 1 1 1 1 1 1 1|1 0 1 1 1 1 1 1|1 1 0 1 1 1 1 1|1 1 0 0 0 0 0 0|

A subnet mask can be represente by a '/' followed by the number of leading one's in the submask, for example, the following IP adress and subnet mask : 
- IP address : 192.168.1.10
- subnet mask : 255.255.255.0

can also be written as : 192.168.1.10/24, because if we represent the subnet mask in its binary form, it will begin with 24 ones followed by 8 zeroes.

## Classes

for the History, there was what we call classes of IP address, but it is an obsolete network addressing architecture, it was the following :
 
| |range |default subnetmask |
|----|----|----|
A|1.0.0.0 - 126.255.255.255|255.0.0.0|
B|128.0.0.0 - 191.255.0.0|255.255.0.0|
C|192.0.0.0 - 223.255.255.255.0|255.255.255.0|
D|224.0.0.0 - 239.255.255.255||
E|240.0.0.0 - 255.255.255.255||

Class A network: 
- 126 possible different networks
- approximately 16 million possible IP addresses per network

Class B network:
- 16 320 possible different networks
- 65 536 possible IP addresses per network

Class C network :
- 2 097 152 possible different networks
- 256 possible IP addresses per networks

Class E : reserved for multicast

Class D : reserved for experimental uses

note the range 127.0.0.0 - 127.255.255.255 is not listed everywhere. This is because this range is reserved and used for the loop-back IP address, meaning this refer to the own computer addresses.

But as we see for class A, there are very few network and way too many host per network, so we nowdays uses classless network, which is more flexible. But some remain from theses classe like the reserved range of class E.

A classless IP address could be something like 46.25.165.23/255.255.255.0. Here we have an IP address in range of class A but with another default subnet mask.

## Private IP address

In order for the current model to work, each IP address needs to be unique, if you have to IP address that exists and match different devices, than you have no way to know which is the one you want your data to be sent.

But with IPv4, there is only about 4 billions different unique IP addresses. It looks like big, but is not that much if we think about it. In a home for a single person, you might need about 4 - 5 different IP addresses, (laptop, computer, printer, watch, ...). Knowing we are about 7 billions on earth, we can run out really rapidly.

That is where private IP addresses comes into places, together with NAT (Network address translation).

Basically there are ranges of IP that have been said to be private, it can not be a public IP adress, there are the ranges : 
| |range |default subnetmask |
|----|----|----|
A|10.0.0.0 - 10.255.255.255|255.0.0.0|
B|172.16.0.0 - 172.31.255.255|255.255.0.0|
C|192.168.0.0 - 192.168.255.255|255.255.255.0|

And what happens is for example, your internet provider gives you only one public IP address, and then your modem gives your devices private IP address.

When your devices want to communicate to internet, your devices ask your modem to make the request for you. And thanks to NAT, your modem know to which devices within your network to sends the response.


## Switches

The switch are layer 2 devices (see OSI layers below)

Let's say you have two computer in the same room and you want to send data from one another.

You could connect both computer directly using an ethernet cable, but you will need to set up many other things in order for it to works.

What you can use on the other side is what we call a switch.

A switch allow you to make two computer communicate together, it will need A source MAC address and a destination mac address to know where to sends data.

What we call a CAM (content addressable memory) table, which looks like this :

|Vlan|Mac Address|Type|Ports|
|----|----------|----|-----|
|1|0001.4298.a262|DYNAMIC|Fa0/4
|1|0009.7ce3.3271|DYNAMIC|Fa0/3
|1|00d0.9752.8936|DYNAMIC|Fa0/2
|1|00e0.b059.0a97|DYNAMIC|Fa0/1

VLAN: to know which adresse are on the same networks, to allow a swith to make different network.

Mac Adresses / Ports : The device's Mac adress connected to the corresponding ports

The CAM table is at start empty, and is populated each time a devices tries to sends data. The switch knows its Mac address and associates it with where port it came from.

Note: if a switch recieves a frame to be sent to a Mac address not present in the table, it will sends the frame to every port connected to it !


## Routers


Routers are layer 3 devices (see OSI layers below)

It is what allows you to make to separate networks communicate together.


```mermaid
flowchart TB
    subgraph B1[56.138.1.2/24]
    B
    end
    subgraph A1[56.138.1.3/24]
    A
    end
    A1<-->s1{"switch 1"}
    B1<-->s1

    subgraph C1[41.152.15.3/24]
    C
    end
    subgraph D1[41.152.15.2/24]
    D
    end
    C1<-->s2{"switch 2"}
    D1<-->s2

    subgraph r1[ ]
        direction LR
        r1_11("56.138.1.1/24")
        r_1@{ shape: lin-cyl, label: "router 1" }
        r1_12("192.168.1.13/24")
    end

    s1<-->r1_11

    subgraph r2[ ]
        direction LR
        r2_12("192.168.1.12/24")
        r_2@{ shape: lin-cyl, label: "router 2" }
        r2_21("41.152.15.1/24")
        r2_31("163.172.250.12/28")
    end

    subgraph i[ ]
        direction LR
        i2_12@{ shape: cloud, label: "Internet" }
    end
    s2<-->r2_21
    r1_12<-->r2_12
    i2_12<-->r2_31
```


for example in the above diagram, there are two networks, which consist both of 2 devices connected to a switch, if you connect both network to the same routers, they should be able to communicate with each other. 

Now if both network are connected to different routers, each routers will need a routing table to know where to send data depending on the final IP address.

for example, if A (56.138.1.3/24) wants to communicate with C(41.152.15.3/24) then:
- 'B' IP address is not within 'A' network, so 'A' should have what we called a default gateway, to know where to send the data in this case, here the 'router 1'.
- Then when the packet arrives to 'router 1'
- Here 'router 1' must have a routing table which looks like :

| Finale network | next hops IP address | 
|-------|------|
|41.152.15.0/24|192.168.1.12/24|
- So ther router will send the packet to the next router, here 'router 2' and if the the finale IP address is to a network connectec to the router (here our case) then the packet is sent to the corresponding switch of that network. In the other case, this router should have itself another routing table to know where to send the packet next.


## Default gateways

Default geteways, is the IP a packet should be send whenever you tries to communicate with an IP address outisde your network. It looks kind of a routing table, for example, for 'A' in the above diagram, it should look like this:
| Finale network | next hops IP address | 
|-------|------|
|0.0.0.0/0|56.138.1.1/24|

Basically in the above diagram, when 'A' wants to reach 'C', which has an IP address outisde the network of 'A', then 'A' needs a way to know where to sends the packet in that case. Here it is the IP address of the interface of the router on the side of 'A' network.



## OSI layers

The OSI is a model to describe what happens when two applications need to communicate over internet.

| level | name | what it does | some devices |
|-------|------|--------------|--------------|
| layer 7 |application | Prepare the data which needs to be sent | None (software)
| layer 6 | presentation | Make the data 'presentable': data format (HTML, XML, PNG, ...), encryption (SSL) | None (software)
| layer 5 | session | job is to: Opens up the commmunication (using lower layers), keep it opens and end it | None (software)
| layer 4 | transport | Choose protocole to be used (TCP / UDP), chose source and destination ports | None (software)
| layer 3 | network | Finds next IP to sends the packets depending on final IP | routers, multi-layer switches 
| layer 2 | data link | Sends frame to correspondinc MAC address | switches
| layer 1 | physical | sends the data | ethernet cables, Hubs, WAP

# Glossary

- ARP: Address Resolution Protocol: The protocole used to map an IP address to a corresponding physical address (MAC).
- CAM: table: Content addressable memory. 
- DHCP: Dynamic Host Configuration protocol. A protocol to automatically assign IP addresses to devices.
- DNS: Domain Name System.
- IP: Internet Protocol.
- LAN: Local Area Network.
- MAC: Media Access Control. Unique address associated to a device to be identified by another device.
- OSI: Open System Interconnections.
- VLAN: Virtual LAN.
