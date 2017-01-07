# # Overall Design

** Call Flow Steps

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

** Call Flow Diagram 

[[https://cloud.githubusercontent.com/assets/18468187/21739508/a00f047a-d46a-11e6-87a1-3a8f27340cc5.png]]