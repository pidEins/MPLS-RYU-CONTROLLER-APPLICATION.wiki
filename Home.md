# Overall Design:

## Call Flow Steps

• First user will do the configuration using curl or REST API like

curl -X POST -d ‘{ "prefix":"10.0.1.0/24", "port":"1", “router_type”: ”LFR” }’ http://localhost:8080/router/0000000000000001

The curl command will send this data to the SimTP application over the WebSocket.

•  Now SimTP Application will parse this information and then creates the unique label corresponding to the information and then stores this information into internal data structure like:

Prefix	    Out_Port	Label	Router Type
10.0.1.0/24	1	10	LFR/LER
			
Note: LFR stands for “Label Forwarding Router”. (Intermediate Router) 
           LER stands for “Label Edge Router”. (Ingress or Egress Router) 

• After storing the information, controller will push the flow to corresponding routers using Flow_Mod Message.

•  Now If the one host tries to ping the another then it will trigger an ARP request to discover the gateway MAC   address.

• OVS switch kernel module will checks the ether_type value. If ether_type is MPLS then it will match the mpls_label in the flow entry and forwards the packet else the gateway forwards the packet to the controller.

Note: Currently we are reusing MPLS ether_type and label for our implementation. But if we get some bandwidth then we will implement new message fields specific to SimTP. 

• As we know, here the ether_type is ARP So the gateway will forward the packet to controller and the controller writes a flow to the gateway to learn the host, and tells it to send an ARP reply.

• The host receives the ARP reply and sends an ICMP packet.

• The packet enters the default gateway (LER or ingress router) of the host.

• The packet matches one of the flows and is sent to the controller.

• The controller chooses a label based on the destination IP.

• The controller writes a flow to the LER or ingress router that matches the source and destination IP address, pushes a MPLS label to the packet and sends it through the port that is connected to the LFR or intermediate router.

• Once LFR receives the packets, it will check for ether_type and in case of MPLS, it parses the Label Header and based on the label, it will do look up and get the out_port value. Then it will forward the message to Egress Router.  

• Similarly once Egress router receives message, and it will check for the ether_type and based on the label    lookup, it will forward the packet to the receptive out_port.

## Call Flow Diagram 


## Low-Level Design for each module

The Low-Level design will have the class level details and the flow diagrams to provide the call flow details. 

### Application Development on top of RYU for SimTP protocol

To run the application, user must run the command on controller 

ryu-manager --verbose ryu/app/rest_simTP.py

The application has two components

     1. User configuration using REST API

     2.  SimTP Ryu Application

#### User configuration using REST API

Networks administrators can get, set and delete data for each router using the REST API that is defined in the controller. Administrators can use HTTP commands GET, POST and DELETE to do this.

We want to pass the following messages to the controller as routing information:

    •   Network address/Mask and Output port for a given router: This information will help the controller to          
decide that out port.

 •  Router type (LER/LFR): we need router type to distinguish between Edge router and intermediate router. In our case, intermediate router will not connect the controller for new flow because once user will do the configuration, controller will immediately push the flow entries to the switch.  

To achieve this, we must add two new keywords in the REST API
a.	prefix 
b.	router_type   

For example: user want to add to send a packet which comes with destination address “10.0.1.*” through port 1 then my prefix value will be “10.0.1.0/24” and port value should be 1 as mentioned below in the curl command.  

curl -X POST -d ‘{ "prefix":"10.0.1.0/24", "port":"1", “router_type”:”LFR” }’  http://localhost:8080/router/0000000000000001












#### Call Flow Diagram for user configuration using REST API

 

### SimTP Ryu Application

To reduce the complexity, it takes advantage of Object Oriented Programming to encapsulate the different stakeholders of an openflow controller.

The main classes are the following

• RestRouterAPI: It’s the main class, the one that inherits from RyuApp. This class contains four event handlers for the following events: EventOFPPacketIn, EventOFPFlowStatsReply, EventOFPStatsReply and EventDP which is a non-OpenFlow event contaied in the ryu.controller.dpset module.The OpenFlow controller part of Ryu automatically decodes OpenFlow messages received from switches and send these events to Ryu applications which expressed an interest using ryu.controller.handler.set_ev_cls.  

• RouterController: This class inherits from ryu.controller.ControllerBase class, and aims to extend its functionality, focused on the scenario of an IP router. Implements the methods to add, delete and access to the routers listed by the Ryu OpenFlow Controller. Also, implements the methods for REST commands handling to set/get/delete the user configured router specific information.

• Router: Dictionary class. Contains at least one VlanRouter object. An instance of this class corresponds directly to one of the OpenFlow Switches of the network. This class implements several methods for writting, reading or deleting data on the VlanRouters, such as routes or Vlan tags.

• VlanRouter: This class implements the intelligence of an Vlan Router for a Vlan tag (vlan_id). If it’s the case, as it is ours, that no Vlan tags are being used, the vlan_id is zero. This is the most important class from control perspective. It contains information about the router’s IP addresses, static and default routes, and implements all the methods for handling that data. Also, implements a packetin method that discriminates packets by tipe (ARP, ICMP or TCP/UDP), and all the methods to handle those kinds of packets.


• OfCtl: This class implements methods to write and delete flows with different OpenFlow versions. Also, implements methods to send ARP and ICMP messages.

• Data structure classes: Classes that encapsulate IP addresses, routing tables, Ports, etc. These classes are Route, RoutingTable, Address, AddressData, SuspendPacket, SuspendPacketList, Port and PortData.
The module also contains several useful functions such as string to number transformations or mask application to IP addresses.


Next diagram will be showing the relationship between the classes and it will list down the data members and Methods. 






 

				Figure: class diagram
 

			     Figure: class diagram. 


2.2.1.4.  Call flow steps of the SimTP Application Code

1. whenever flow miss happens at router, it will send the packet_in message to controller.

2. Once controller main thread receives the message, it will raise the packet_in event.

3. _packet_in_handler API (RouterController class) will get called because it is registered with packet_in event.

4. Now packetin_handler API has the msg object. So it will parse the dp_id from the message and we know that dp_id is a unique id for each router.

5. I will iterate through the Router_list (which is a data member of RouterController class) and will extract the particular Router which matches with the dp_id.

	For router in Router_List:
		if dp_id == Router.dp_id:
			“extract router data”

6.  Once we find the router then we need to find the out_port for a specific destination address. As we know that a router can have multiple, route entries or prefix entries configured by the user. So we need to find the entry corresponding to this particular destination address present in the message.

To achieve this, we need to parse the destination address from the message and then we need to match this address with the list of prefixes configured by the user.

	For p in Router.PrefixData():
		if dst_add == p.prefix_address:
			“extract prefix data”

7. Once we get the prefix then we can find the out_port and label because prefix is a object of Prefix class which has the prefix_address, port_number, router_type and label member variables.

8. Now send the flow mod message to the router with the data + actions. This data and actions depends on the received message type and router type

a. if “message_type == IPV4” then data field will be mpls_label and action list will be {push_label, set_label, out_port:N, NORMAL}	

b.  if “message_type == MPLS” && “router_type == LER” then action list will be {pop_label, out_port: N, NORMAL}

c. if “message_type == ARP” then data field will be “mac_add” of gateway and action list will be {arp_reply}

![](file:///C:/Users/jsing/OneDrive/Pictures/Image1.png)
