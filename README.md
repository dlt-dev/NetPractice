# NetPractice

*This project has been created as part  
of the 42 curriculum by jdelattr*  

/// Description

NetPractice project,  
In this project we will configure small-scale networks.
This project involves solving networking problems to make a network  
function properly.  
To do so, it is necessary to understand how  
TCP/IP addressing works, including concepts such as subnet mask and default gateway.  
We must complete 10 levels (i.e., 10 exercises) and submit them in our  
Git repository.

/// Instructions

1 download the file attached to the project’s page.  
2 extract the files in whatever folder you want.  
3 In this folder, run the run.sh file. This shell script will launch a web server and
open your preferred web browser to the dedicated page.
4 The NetPractice interface should open in your web browser.
5 You can practice if you input your login in the field, using your  
personal configuration / Or start the evaluation

For each level, a non-functioning network diagram appears.  
At the top of your window, you will see one or multiple goals to achieve:  
adjust the available configuration so that the network functions properly.  

When you have successfully completed a level, a new button will appear.  
Click on this button to get to the next level.  

At the bottom-right of the webpage, you will see logs.  
They can be helpful to understand why your configuration is wrong,  
for example, if a gateway is missing or an IP address is invalid.  

To succeed, modify the unshaded fields until your network configuration is correct.  

To complete this assignment, it is strongly recommended to understand how addressing  
works in a network in which there are devices such as routers and switches.  
Read about TCP/IP addressing.  

/// Resources

https://www.youtube.com/watch?v=5WfiTHiU4x8
**what is an IP Address? // You SUCK at Subnetting // EP 1**

https://www.geeksforgeeks.org/computer-networks/routing-tables-in-computer-network/
**Routing Tables in Computer Network**

https://www.geeksforgeeks.org/computer-networks/introduction-to-subnetting/
**Introduction To Subnetting**

https://www.geeksforgeeks.org/computer-science-fundamentals/what-is-an-ip-address/
**What is an IP Address?**

TCP/IP:

- Trancmission Control Protocol (TCP) is a set of standards based on a scheme allowing users, softwares, etc ...  to identify
a subnet or a specific host to comminicate with.

- IP is an adress you could imagine as a Mailing Adress, suitable for routing data to a chosen destination. Every IP adress are made 
of their subnet adress, their broadcast adress, and their host adress. What we are typically going to do in this 
exercise is - among other things - to distinguish these IP's components.

- The subnet adress allows us to know the first adress from a range of other adresses, so various devices can locally communicate
with each other.

- Meanwhile the broadcast adress is used to broadcast the data from and to all the devices connected on the same subnet. It is the latest
IP adress of the range we previously talked about.

Subnet Masks:

- To distinguish all these components, we need to understand a machine's IP adress is always joined with a subnet mask, 
which is crucial in order to specify the range of the adresses / the subnet we want our device to be connected to.

Default Gateway:

- When the source wants to reach a destination which is outside its network then, the source uses the default gateway to forward the 
data and locate the destination's network so that data should reach its intended destination. In other words, the default gateway allows 
devices that are not locally connected/ part of the same network, to share data.    

Routers & switches:

- The main objective of a router is to connect various networks simultaneously, meanwhile switches are aimed for connecting various
devices simultaneously, on the same network.

OSI layers:

The Open Systems Interconnection (OSI) model is a conceptual framework that divides network communications functions into seven layers. 
Sending data over a network is complex because various hardware and software technologies must work cohesively across geographical 
and political boundaries. 
The OSI data model provides a universal language for computer networking, so diverse technologies can communicate using 
standard protocols or rules of communication. 
Every technology in a specific layer must provide certain capabilities and perform specific functions to be useful in networking. 
Technologies in the higher layers benefit from abstraction as they can 
use lower-level technologies without having to worry about underlying implementation details.
Concepts studied are TCP/IP addressing, subnet mask, default gateway, routers and switches, OSI layers. 

/// Submission details
  
10 exported configuration files (one per level) and the README.md file
must be placed at the repository root.  
