## Packet Tracer Download

* [Lab 2-1](https://champlain.instructure.com/courses/2088102/assignments/31053546/submissions/4076874?download=281835115)

## Network Diagram
![2-1techjournal](https://github.com/seabar24/NET330/assets/71162295/5d8ce174-e485-46b2-b4b4-8fae5f6669b2)

## Different Modes on Cisco Router
![image](https://github.com/seabar24/NET330/assets/71162295/aa1be283-fae7-4518-8d7e-37ec5a0c8ca4)
Source: https://www.geeksforgeeks.org/cisco-router-modes/#

* `enable` - Changes user to elevated privileges in Switch CLI. 
* `configure` - Switches from elevated privileges to configuration mode on the switch. Allows for configuring ports/interfaces.
* `interface FastEthernet 0/x` - Allows you to select the exact interface you want to make changes for. 'x' being the number of the interface you wish to interact with.
## VLANs
### Creation
* For creation of and assignment of VLANs, go within CLI of Switch and enter privileged mode (`router#`).
* Make sure Switch is in `vlan database` and server is in `vtp server`.
* Then you create the vlan with the command: `vlan x name _name_`. Replacing x and name with the number and name of the vlan you want.
* Exit and use `show vlan` to see vlan database.
### Assignment
* Once vlan has been created, set the appropriate switchport with the corresponding vlan using `switchport access vlan x`.
## Access and Trunk ports
### GUI
* To set Access or Trunk Ports, go within Switch and head over to "config" tab. You can then select the interface and change the tab that says "Access" and "Trunk" to the appropriate settings for that interface.
### CLI
* Go within switch CLI and change to configuration mode (`router(config)#`).
* Go within the interface you wish to change (`interface FastEthernet 0/x`).
* Type in command: `switchport mode x`. Where x can either be Trunk or Access depending on what you need the interface to be.
## Configure Interfaces in "ranges"
- These commands are used to setup VLANS on multiple ports on a switch.

`(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)`

`(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)`
## IP Routing
`(config)ip routing (turns on routing on multilayer switches)`

`(config)interface vlan x (brings you into vlan interface config mode)`

`(config-if)ip address 10.x.x.x 255.x.x.x`

`(config-if)no shutdown`
* NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan