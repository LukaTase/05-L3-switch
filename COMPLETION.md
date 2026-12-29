# Routing-Capable Switch Network

BuildTheNet · Verified

Enabled routing on the multilayer switch.

## Objective

Enable routing on the multilayer switch.
Create an SVI for each VLAN with the gateway address.
Keep the access ports and VLANs from the departmental design.
Add a default route or uplink toward the rest of the network.

## Starting state

Pemberton has doubled in size and the router-on-a-stick link is saturated every afternoon. Move inter-VLAN routing into a Layer 3 switch: switched virtual interfaces for each department, routed in hardware.

## Commands and actions

    Switch-1> en
    Switch-1# conf t
    Switch-1(config)# interface FastEthernet0/5
    Switch-1(config-if)# exit
    Switch-1(config)# vlan 10
    Switch-1(config-vlan)# ip address 192.168.10.1 255.255.255.0
    Switch-1(config-vlan)# exit
    Switch-1(config)# ip routing 
    Switch-1(config)# vlan 10
    Switch-1(config-vlan)# ip address 192.168.10.1
    Switch-1(config-vlan)# ip address 192.168.10.1 255.255.255.0
    Switch-1(config-vlan)# exit
    Switch-1(config)# interface vlan 10
    Switch-1(config-if)# ip address 192.168.10.1 255.255.255.0
    Switch-1(config-if)# no shutdown 
    Switch-1(config-if)# exit
    Switch-1(config)# interface vlan 20
    Switch-1(config-if)# ip address 192.168.20.1 255.255.255.0
    Switch-1(config-if)# no s
    Switch-1(config-if)# no shutdown 
    Switch-1(config-if)# exit
    Switch-1(config)# interface vlan 30
    Switch-1(config-if)# ip address 192.168.30.1 255.255.255.0
    Switch-1(config-if)# no shutdown 
    Switch-1(config-if)# exit
    Switch-1(config)# show runnig conf
    Switch-1(config)# interface range FastEthernet0/2-5
    Switch-1(config-if)# switchport mode access 
    Switch-1(config-if)# s
    Switch-1(config-if)# switchport access vlan 10
    Switch-1(config-if)# no  s
    Switch-1(config-if)# no  shutdown 
    Switch-1(config-if)# exit
    Switch-1(config)# interface range FastEthernet0/6
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 20
    Switch-1(config-if)# no shutdown 
    Switch-1(config-if)# exit
    Switch-1(config)# interface range FastEthernet0/7
    Switch-1(config-if)# switchport mode access
    Switch-1(config-if)# switchport access vlan 30
    Switch-1(config-if)# no shutdown
    Switch-1(config-if)# exit 
    Switch-1(config)# interface FastEthernet0/1
    Switch-1(config-if)# no switchport 
    Switch-1(config-if)# ip address 10.0.0.1 255.255.255.252
    Switch-1(config-if)# no shut
    Switch-1(config-if)# exit
    Switch-1(config)# ip route 0
    Switch-1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2

## Final verified state

- Passed — Enable routing on the multilayer switch.
- Passed — Create an SVI for each VLAN with the gateway address.
- Passed — Keep the access ports and VLANs from the departmental design.
- Passed — Add a default route or uplink toward the rest of the network.

Skills practiced — SVIs, Layer 3 Switching, Inter-VLAN Routing

https://www.buildthenet.io/projects/proj-pt-05-l3-switch
