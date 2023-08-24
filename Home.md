### ARP PROTOCOL ASSIGNMENT

## Use the provided pcap file (Arp) to answer the following questions.

## 1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.

### a. What is the 48-bit Ethernet address of your computer?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/3f0f5d94-0798-45ee-bcd9-169ec7a5034d)

From the Above Screenshot, While Analyzing the HTTP /GET Packet transmitted from computer to server, The Ethernet Address of computer is **00:d0:59:a9:3d:68**.

### b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/16da81e0-c335-43c5-a748-f79de8fcbbc0)

From the Above Screenshot, While Analyzing the HTTP /GET Packet transmitted from computer to server, The Ethernet Address of Frame is **00:06:25:da:af:73**. This Ethernet Address is the address of gaia.cs.umass.edu.

### c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/b855abb1-c92b-4240-a6de-d5af5cb7cded)

From the Above Screenshot, While inspecting the two-byte Frame type field, The hexadecimal Value is **0x0800**. Data Link Layer is the upper layer protocol corresponding to this two-byte Frame type field.

## 2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.

### a. What is the value of the Ethernet source address?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/bbd5528f-55f5-4683-974c-f5180c68540a)

From the Above Screenshot, While Analyzing the contents of the Ethernet frame Containing the first byte of the HTTP response message, The Ethernet Source Address is **00:06:25:da:af:73**.

### b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/04ba137e-fcb4-48dc-a4a9-8a79bb585387)

From the Above Screenshot, The Destination address in the Ethernet Frame is **00:d0:59:a9:3d:68**. This Ethernet address is the address of the computer.

### c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/2fc13813-55be-42a6-a09c-64b3b7a06770)

From the Above Screenshot, while inspecting the two-byte Frame type field, the hexadecimal Value is **0x0800**. Data Link Layer is the upper layer protocol corresponding to this two-byte Frame type field.

## 3. Answer the following questions based on the contents of the ARP Request packets.

### a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/aac9e8ed-aed9-499e-8d78-a5998e900d58)

From the Above Screenshot, The hexadecimal value of source address in the Ethernet frame is **00:d0:59:a9:3d:68** and the destination address is **ff:ff:ff:ff:ff:ff**.

### b. Give the hexadecimal value for the two-byte Ethernet Frame type field.

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/3b84b76f-2d86-405b-8eca-63210ca9c371)

From the Above Screenshot, while inspecting the two-byte Frame type field, the hexadecimal Value is **0x0806**.

### c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/b6e24611-671f-4612-89c3-14d4d9dcdc81)

From the Above Screenshot, From the very beginning of the Ethernet frame does the ARP opcode field is **20 Bytes**.

### d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/14596140-7bde-4397-a4ec-e1c96e3c27e1)

The Value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made is **1**.

### e. Does the ARP message contain the IP address of the sender?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/7dbde139-0738-44d0-884b-1da024eb07fe)

From the Above Screenshot, ARP Message contains the IP address of the sender, IP Address of the sender is **192.168.1.105**.

### f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/5732a547-53e3-48b0-b10c-e9c653f23bd0)

From the Above Screenshot, In the ARP Request the question appear in the destination IP address **192.168.1.1**.

## 4. Answer the following questions based on the contents of the ARP Reply packets.

### a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/f87c70d7-b36f-429f-bdbf-9795b585af70)

From the Above Screenshot, From the very beginning of the Ethernet frame does the ARP opcode field is **20 Bytes**.

### b. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/82fbd8dd-dbb6-4497-932c-d66f448b0a7e)

The Value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made is **2**.

### c. Where in the ARP message does the “answer” to the earlier ARP request appear – the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/6002cb3b-3b3d-4bad-a870-a8814e9dd2ee)

In the ARP message the "answer" to the earlier ARP request appears in the Sender IP Address Column of the machine having the Ethernet address whose corresponding IP is being queried.

### d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/6511eb97-c975-45ac-8cac-af181dafb0b1)

From the Above Screenshot, the hexadecimal value of source address in the Ethernet frame is **00:06:25:da:af:73** and the destination address is **00:d0:59:a9:3d:68**.

### e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?

![image](https://github.com/giridharan-6701/ARP_Assignment/assets/94190302/6059ec08-b92d-4faf-8893-a221aec2b93e)

From the Above Screenshot, For Packet 6 there is no ARP Reply because while analyzing the packet, the message is unicast **192.168.1.104** to **192.168.1.117**, Since our IP Address 192.168.1.105, The ARP Reply for the packet number 6 will be sent to **192.168.1.104**.