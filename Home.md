# 1) HTTP GET message.
### a) What is the 48-bit Ethernet address of your computer?
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/021598cc-5f64-4d8f-81df-2f56838d036d)

### b) What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/c2d4e745-70e1-43d2-9e44-f9f08bd0c79f)
- NO, its not the address of gaia.cs.umass.edu
- Destination: LinksysG_da:af:73 (00:06:25:da:af:73)

### c) Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?
-Hexadecimal value Type: **IPv4 (0x0800)** 
- It correspond to **IP Protocol**. The frame type filed indicates that the next layer above IP – the layer to which the payload of the Ethernet frame will be passed – is IP.

# 2) HTTP response message
### a) What is the value of the Ethernet source address?
- Source: LinksysG_da:af:73 **(00:06:25:da:af:73)**
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/162d4fbc-497a-4e7d-af32-4292509fc20a)

### b) What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?
- Destination Address : **00:d0:59:a9:3d:68** **(AmbitMic_a9:3d:68 (00:d0:59:a9:3d:68))**
- Ethernet address of my computer : NO
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/6fc584a8-13d2-4741-99f5-97fb95523b4d)

### c) Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?
- Hexadecimal value for the two-byte Type: **IPv4 (0x0800)**
- This corresponds to the IP protocol .
- The frame type filed indicates that the next layer above IP – the layer to which the payload of the Ethernet frame will be passed – is IP.
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/e392f4a9-c6bf-43e5-b1ff-b07ef5a990cf)

# 3) ARP Request packets
### a) What are the hexadecimal values for the source and destination addresses in the Ethernet framecontaining the ARP request message?
- Src: **AmbitMic_a9:3d:68 (00:d0:59:a9:3d:68)**
- Dst: **Broadcast (ff:ff:ff:ff:ff:ff)**
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/24895fd8-73d3-4c26-b269-da803ab09e79)

### b) Give the hexadecimal value for the two-byte Ethernet Frame type field. 
- Type: **ARP (0x0806)**
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/7f6a1001-bc78-468f-90bd-54eab12e6bf7)

### c) How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?
- ARP opcode field begin **20 Bytes**

### d) What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?
- Opcode: **request (1)**
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/c756ccaa-e7c4-41ee-b83b-0036d16a2077)

### e) Does the ARP message contain the IP address of the sender?
- Sender IP address: **192.168.1.105**
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/bbaabeb9-5705-4679-b454-b80f41b61de4)

### f) Where in the ARP request does the “question” appear –the Ethernet address of the machine whose corresponding IP address is beingqueried?
- Target MAC address: 00:00:00_00:00:00 (00:00:00:00:00:00) to question the machine whose corresponding IP address (192.168.1.1) is being queried.

# 4) RP Reply packets
### a) How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?
- Bytes found in ARP opcode field : **20 Bytes**

### b) What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?
- Opcode: **reply (2)**
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/4873b927-2fb7-40b2-9484-fc5f0ea955bd)

### c) Where in the ARP message does the “answer” to the earlier ARP request appear –the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?
- The answer to the earlier ARP request appears in the "Sender MAC address" field, which contains the Ethernet address 00:06:25:da:af:73 for the sender with IP address 192.168.1.1
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/d6f4f2b9-235f-4e22-9783-019d979b1f2d)

### d) What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?
- The hex value for the, source address is **00:06:25:da:af:73** and for the destination is **00:d0:59:a9:3d:68** .
- ![image](https://github.com/ddeepika42/IP-LAB-5A/assets/59677495/3acf69b3-b1c7-4790-8384-8c1b7976cff9)

### e) There is yet another computer on this network, as indicated by packet 6 –another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?
- There is no reply in this trace, because we are not at the machine that sent the request. The ARP request is broadcast, but the ARP reply is sent back directly to the sender’s Ethernet address













    

    



   
